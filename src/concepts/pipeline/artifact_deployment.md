# BigQuery Artifact Deployment

Artifacts that get deployed automatically, usually during nightly Airflow runs, to BigQuery include:

- user-defined functions
- datasets
- tables
- views

## Dataset Deployment

Terraform will deploy datasets defined in [bigquery-etl](https://github.com/mozilla/bigquery-etl) and [private-bigquery-etl](https://github.com/mozilla/private-bigquery-etl) and datasets that are configured via [cloudops-infra](https://github.com/mozilla-services/cloudops-infra/blob/master/projects/data-shared/tf/prod/envs/prod/bigquery-new/namespaces.auto.tfvars.json). The dataset deployment is triggered via Jenkins whenever bigquery-etl publishes a new container or after schema deployment.

## User-defined Function (UDF) Deployment

There are two categories of user-defined functions:

- UDFs for internal use only: These UDFs are published to the `udf` and `udf_js` datasets in the `moz-fx-data-shared-prod` project and managed via [bigquery-etl](https://github.com/mozilla/bigquery-etl/tree/main/sql/moz-fx-data-shared-prod/udf)
- public UDFs that can be used even outside of Mozilla projects: These UDFs are published to the `mozfun` project and managed via [bigquery-etl](https://github.com/mozilla/bigquery-etl/tree/main/sql/mozfun)

The UDF deploy is triggered through the `publish_public_udfs` and `publish_persistent_udfs` Airflow task in the [`bqetl_artifact_deployment`](https://workflow.telemetry.mozilla.org/tree?dag_id=bqetl_artifact_deployment) Airflow DAG. The DAG no longer runs on a nightly schedule; it is triggered by CircleCI on merges to `main` and by Jenkins after schema deploys, and tasks can still be triggered manually by clearing them. To avoid redundant overlapping runs, the DAG skips a run if another run is already queued, unless the `generate_sql` parameter is set.

## Table Deployment

Tables get deployed through the [`publish_tables_and_views` Airflow task](https://workflow.telemetry.mozilla.org/tree?dag_id=bqetl_artifact_deployment), which replaced the former separate `publish_new_tables` task. This task will run all SQL generators, generate schemas for each query and will deploy schemas for tables and apply any schema-compatible changes for existing tables across `moz-fx-data-shared-prod`, `moz-fx-data-experiments`, `moz-fx-data-marketing-prod`, `moz-fx-glam-prod`, and `moz-fx-data-bq-people`. The task will fail if changes that are incompatible with existing schemas (such as removing fields or changing field types) are to be applied. New tables are first initialized via a separate `bqetl_artifact_initialize` Airflow DAG, which runs `bqetl query initialize` across `moz-fx-data-shared-prod`, `moz-fx-data-experiments`, `moz-fx-data-marketing-prod`, and `moz-fx-data-bq-people`.

Static tables, which are deployed from CSV files rather than generated SQL, are published separately via the `publish_static_tables` task for `moz-fx-data-shared-prod` and `mozdata`.

After tables and views are deployed, the `publish_bigeye_monitors` task in the `bqetl_artifact_deployment` DAG pushes merged `bigconfig.yml` monitor definitions to [Bigeye](https://github.com/mozilla/bigquery-etl/blob/main/docs/reference/bigconfig.md) via the Bigeye CLI.

## View Deployment

View deployment happens together with table deployment in the [`publish_tables_and_views` Airflow task](https://workflow.telemetry.mozilla.org/tree?dag_id=bqetl_artifact_deployment), which replaced the former separate `publish_views` task. This task will run all SQL generators, which ensures that SQL for generated views will be available. Only views with either changes to their SQL definition, schema, metadata or newly created views will be deployed.

Views that have been defined in bigquery-etl will be tagged with a `managed` label. This label is used to automatically remove views from BigQuery that have been deleted in bigquery-etl. Having this label ensures that manually created views or views created through other tooling won't get deleted as part of this process.

Views get published to `moz-fx-data-shared-prod` and publicly-facing views get published to `mozdata`.

## Managed Table Cleanup

A separate [`bqetl_managed_table_cleanup`](https://github.com/mozilla/telemetry-airflow/blob/main/dags/bqetl_managed_table_cleanup.py) Airflow DAG runs daily to clean up artifacts no longer defined in bigquery-etl. It labels tables whose source directory has been removed as `orphaned_on` and sets a 30-day expiration, and it opens pull requests to delete managed tables and views past their `deletion_date`, requesting review from the table owners.
