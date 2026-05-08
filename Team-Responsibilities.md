# Team Responsibilities

This page summarizes the project role distribution.

## Roles

| Role | Responsibility |
|---|---|
| Environment setup | Repository structure, Git workflow, Docker Compose base |
| Ingestion | Kafka topics and Python producers |
| Aggregations | Flink aggregation job with tumbling windows |
| Anomalies | Flink anomaly detection jobs |
| BI and persistence | Elasticsearch and Kibana dashboards |
| DevOps and testing | Integration, DLQ, throughput, latency and final validation |

## Aggregation Role

Responsible for:

- Creating the Flink aggregation job.
- Consuming `transactions-online` and `transactions-pos`.
- Applying a 1-minute tumbling window.
- Calculating transaction metrics.
- Publishing results to `transactions-aggregated`.
- Documenting the execution and validation process.

## Anomaly Detection Role

Responsible for:

- Detecting high amount anomalies.
- Detecting same-card bursts.
- Detecting rejected transaction patterns.
- Publishing alerts to `alerts`.

## BI and Persistence Role

Responsible for:

- Configuring Elasticsearch.
- Connecting processed data to Elasticsearch.
- Building Kibana dashboards.
- Creating the required visualizations.

## Testing and DevOps Role

Responsible for:

- Validating the complete pipeline.
- Measuring throughput.
- Measuring end-to-end latency.
- Testing DLQ behavior.
- Ensuring the stack runs with Docker Compose.