# Elasticsearch Initialization

## Objective

Elasticsearch stores processed data and enables analytical querying and dashboard visualization.

## Index Template

Template file:

```text
init/template.json
```

## Purpose

The template applies automatically to:

```text
transactions-*
```

indices.

## Responsibilities

The template defines:

- Field mappings
- Data types
- Shards
- Replicas
- Index configuration

## Important Field Types

| Field | Type | Purpose |
|---|---|---|
| amount | float | Numeric aggregations |
| event_timestamp | date | Time series |
| channel | keyword | Filtering |
| merchant_category | keyword | Aggregations |
| status | keyword | Dashboard filters |

## Importance

Correct mappings are critical because Kibana requires proper field types for:

- Histograms
- Heatmaps
- Time series
- Filters
- Aggregations

## Bootstrap Script

Initialization script:

```text
scripts/bootstrap-es.sh
```

## Responsibilities

The script:

1. Waits for Elasticsearch readiness.
2. Creates index templates.
3. Applies initial mappings.
4. Configures the cluster automatically.

## Fake Data Loader

File:

```text
scripts/load_fake_data.py
```

## Purpose

Loads synthetic transactions directly into Elasticsearch.

Useful for:

- Dashboard development
- Offline testing
- Visualization validation

## Generated Data

The script generates:

- Random amounts
- Cities
- Merchants
- Transaction statuses
- Categories