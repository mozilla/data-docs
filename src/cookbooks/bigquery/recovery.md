# Recovering BigQuery Data

BigQuery keeps deleted and overwritten data for a short time, so most accidental changes can be undone if you act quickly.

| Protection                                                                      | What it covers                                  | How long                           | Who can restore                            |
| ------------------------------------------------------------------------------- | ----------------------------------------------- | ---------------------------------- | ------------------------------------------ |
| [Time travel](https://cloud.google.com/bigquery/docs/time-travel)               | Deleted, expired or overwritten tables          | 7 days by default, 2 days at least | Anyone with sufficient access to the table |
| [Fail-safe](https://cloud.google.com/bigquery/docs/time-travel#fail-safe)       | Emergency recovery after the time travel window | 7 more days                        | Requires help from Google Cloud support    |
| [Zone replication](https://cloud.google.com/bigquery/docs/reliability-disaster) | Failure of a single zone                        | Always on                          | Automatic                                  |

## Restoring a table

To restore a **deleted** table, copy it from a time before it was deleted.
The number after `@` is a time in milliseconds since the Unix epoch:

```bash
bq cp mozdata:analysis.username_my_table@1767225600000 mozdata:analysis.username_my_table_restored
```

To restore a table that was **overwritten or modified**, query its earlier state and save it as a new table:

```sql
CREATE TABLE
  mozdata.analysis.username_my_table_restored
AS
SELECT
  *
FROM
  mozdata.analysis.username_my_table
  FOR SYSTEM_TIME AS OF TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 1 DAY)
```

Restore to a new table and check the result before replacing the original.
A deleted or expired partition can't be restored on its own: restore the whole table from before the partition was removed.

If the time travel window has passed, or the table isn't yours, [ask for help](../../concepts/getting_help.md) as soon as possible.
Tables managed in [`bigquery-etl`](https://github.com/mozilla/bigquery-etl) can often be regenerated with a [backfill](https://mozilla.github.io/bigquery-etl/cookbooks/backfilling_a_table/) instead, as long as their source data is still available.

## Keeping a copy for longer

If a table can't be regenerated, take a [table snapshot](https://cloud.google.com/bigquery/docs/table-snapshots-intro) before making risky changes:

```sql
CREATE SNAPSHOT TABLE
  mozdata.analysis.username_my_table_snapshot
CLONE
  mozdata.analysis.username_my_table
OPTIONS
  (expiration_timestamp = TIMESTAMP_ADD(CURRENT_TIMESTAMP(), INTERVAL 30 DAY))
```

Always set an expiration, and don't use snapshots or restored copies to keep data beyond its normal retention period.

## What isn't covered

- **Loss of a whole region:** BigQuery stores data in a single region, even in multi-region locations such as `US`, and doesn't automatically keep a copy in another region.
- **Long-term retention:** time travel and fail-safe are for recovery, not archiving. For how long data is normally kept, see [Table Layout and Naming](./querying.md#table-layout-and-naming) and [data retention in BigQuery](../../tools/guiding_principles.md#time-based-partitioning-and-data-retention-in-bigquery).
