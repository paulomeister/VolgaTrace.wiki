# Kibana Dashboards

## Objective

Kibana provides real-time analytical dashboards for the VolgaTrace pipeline.

## Dashboard Export

Export file:

```text
dashboard/export.ndjson
```

## Contains

The export includes:

- Dashboards
- Lens visualizations
- Data Views
- Charts
- Dashboard configuration

## Automatic Import

Initialization script:

```text
init/kibana.sh
```

## Responsibilities

The script:

1. Waits for Kibana readiness.
2. Imports dashboards automatically.
3. Verifies successful import.

## Alternative Import Script

```text
kibana/import.sh
```

Useful for:

- Reimporting dashboards
- Debugging
- Manual restoration

## Dashboard Orchestrator

```text
dashboard-init.sh
```

## Responsibilities

Coordinates:

- Elasticsearch readiness
- Kibana readiness
- Dashboard import timing

## Required Visualizations

The project includes:

| Visualization | Description |
|---|---|
| Time series | Transactions over time |
| Heatmap | Activity intensity |
| Histogram | Amount distribution |
| Live counter | Event counters |
| Alerts dashboard | Anomaly visualization |

## Kibana URL

```text
http://localhost:5601
```

## Expected Result

After:

```bash
docker compose up -d
```

Kibana should already contain imported dashboards automatically.