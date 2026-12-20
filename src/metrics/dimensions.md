# Slicing Dimensions

Here we provide definitions and information about our standard slicing dimensions.

Note: the canonical, maintained dimension definitions now live as `[dimensions.*]` TOML blocks in the [metric-hub](https://github.com/mozilla/metric-hub) repository (see `definitions/*.toml` and `opmon/*.toml`), consumed programmatically by OpMon and Looker; Jetstream uses a parallel `[segments.*]` mechanism (not dimensions) for segmenting experiment populations. A generated reference site, built from these TOML blocks by metric-hub's `.script/generate_docs.py`, lists each platform's dimensions with friendly name, description, data source, and SQL `select_expression` at [mozilla.github.io/metric-hub/dimensions/<platform>/](https://mozilla.github.io/metric-hub/dimensions/firefox_desktop/). This page remains a stub template and does not reflect current practice.

In OpMon, a project's `[project.population.dimensions]` list of slugs (in `opmon/<project>.toml`) is matched by slug against the `[dimensions.*]` blocks defined in `definitions/<platform>.toml` (or locally overridden in the project file) to build per-project dashboard filters. A project can also set `project.population.group_by_dimension` to a single dimension slug to facet its dashboard by that dimension. Looker does not consume the `[dimensions]` section directly; filterable fields there come from data source columns (see below).

Table of contents with links to dimensions.

---

Dimensions can also be defined or overridden at the project level: an OpMon project config (`opmon/<project>.toml`) may declare its own local `[dimensions.*]` blocks, or reference platform-level dimensions from `definitions/<platform>.toml` by slug in `project.population.dimensions`. For example, `opmon/performance-review-kenya-2.toml` defines a local dimension:

toml
[project.population]
dimensions = ["country"]

[dimensions.country]
data_source = "baseline_US_and_KE"
select_expression = "metadata.geo.country"
friendly_name = "country"
description = "KE for Kenya or US for USA"

## {{Dimension Name}}

TL;DR: two sentence max.

- Overview:
- What segmentation do we want to capture
- Calculation:
- Definitions of what user has to do to qualify
- Definitions of what telemetry must be sent to qualify.
- At least one working definition
- Link to the dimension's `[dimensions.*]` TOML block (data source and `select_expression`) in [metric-hub](https://github.com/mozilla/metric-hub); note that a data source can also expose all of its columns as dimensions automatically via `columns_as_dimensions = true` on its `[data_sources.*]` block
- Possibly an API-linked graph from STMO
- Common Issues: Failures and Gotchas
- Resources
- Similar dimensions

---

## {{Next Dimension Name}}
