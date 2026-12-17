# Data and experiments

## Nimbus

Nimbus is Firefox's cross-platform experimentation tool.

You can learn more about Nimbus at <https://experimenter.info>.
The current reference for Nimbus events and telemetry is at <https://experimenter.info/data-analysis/telemetry>.

[Jetstream](../datasets/jetstream.md) analyzes Nimbus experiments. Results appear in [Experimenter](https://experimenter.services.mozilla.com).
Custom analysis configs and outcomes live in [`jetstream/` in metric-hub](https://github.com/mozilla/metric-hub/tree/main/jetstream); CI validates them, and merging a PR triggers a re-run of the analysis.

Nimbus experiments are [represented in telemetry](../datasets/experiment_telemetry.md) the same way Normandy experiments are.

Note that `nimbus_events.enrollment_status` has moved to a dedicated `nimbus-targeting-context` ping.

## Normandy

Normandy was an experimentation platform for Firefox desktop. Normandy and SHIELD are no longer in use.

[Jetstream](../datasets/jetstream.md) also analyzes Normandy experiments, although the results do not appear in the experiment console.

Normandy experiments are [represented in telemetry](../datasets/experiment_telemetry.md) the same way Nimbus experiments are.

The [Normandy repository](https://github.com/mozilla/normandy) was archived on 2025-01-29 and is no longer maintained.

## Heartbeat

[Heartbeat](../datasets/heartbeat.md) is a survey mechanism controlled with Normandy.

## Monitoring

We publish [aggregate datasets for experiment monitoring](../datasets/experiment_monitoring.md) to BigQuery.

## Experiment-specific telemetry

Sometimes experiments deploy custom telemetry that is not well-documented elsewhere.
We maintain [a list](../datasets/dynamic_telemetry.md) of these datasets.
