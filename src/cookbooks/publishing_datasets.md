# Making Datasets Publicly Available

Currently, only datasets and query results that are available in BigQuery and
defined in the [bigquery-etl][bigquery_etl] repository can be made publicly available.
See the [bigquery-etl documentation](https://mozilla.github.io/bigquery-etl/cookbooks/creating_a_derived_dataset/)
for information on how to create and schedule datasets. Before data can be published, a data review is
required.

To make query results publicly available, a [`metadata.yaml` file][bigquery_etl_metadata]
must be added alongside the query in bigquery-etl. For example:

```yaml
friendly_name: SSL Ratios
description: >-
  Percentages of page loads Firefox users have performed that were
  conducted over SSL broken down by country.
owners:
  - example@mozilla.com
labels:
  application: firefox
  incremental: true # incremental queries add data to existing tables
  public_json: true
  public_bigquery: true
  review_bugs: # Bugzilla bug IDs of data review
    - 1414839
  incremental_export: false # non-incremental JSON export writes all data to a single location
scheduling:
  dag_name: bqetl_ssl_ratios
```

The following options define how data is published:

- `public_json`: data is available through the [public HTTP endpoint][public_data_endpoint]
- `public_bigquery`: data is publicly available on BigQuery
  - tables will get published in the `mozilla-public-data` GCP project which is accessible
    by everyone, also external users
  - views over the published tables are published separately so the data stays queryable
    through internal/private datasets
- `incremental_export`: determines how data gets split up
  - `true`: data for each `submission_date` gets exported into separate directories (e.g.
    `files/2020-04-15`, `files/2020-04-16`, ...)
    - `false`: all data gets exported into one `files/` directory
  - JSON output files are capped at 1GB each and split into sequentially numbered files (e.g. `000000000000.json`, `000000000001.json`, ...), up to 10,000 files per table
- `incremental`: indicates how data gets updated based on the query and Airflow configuration
  - `true`: data gets incrementally updated
  - `false`: the entire table data gets updated
- `review_bugs`: list of Bugzilla bug numbers of the data review; required, and enforced by CI validation, whenever `public_bigquery` or `public_json` is set
- `legacy`: set to `true` to indicate a dataset that selects only from legacy Telemetry
- static tables (CSV-based) are deployed separately via a `publish_static_tables` task that is
  also part of the `bqetl_artifact_deployment` Airflow DAG

Data for `public_json` gets published when the query runs in Airflow, and metadata of available public
data on Cloud Storage is updated daily through a separate Airflow task. Tables flagged `public_bigquery`
are deployed to the `mozilla-public-data` project via the `bqetl_artifact_deployment` Airflow DAG,
which runs on merges to `main` and after schema deploys rather than on a nightly schedule.

More information about accessing public data can be found in
[Accessing Public Data](../cookbooks/public_data.md).

[bigquery_etl]: https://github.com/mozilla/bigquery-etl
[bigquery_etl_metadata]: https://github.com/mozilla/bigquery-etl#query-metadata
[public_data_endpoint]: https://public-data.telemetry.mozilla.org
