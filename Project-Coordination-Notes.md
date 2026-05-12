# Project Coordination Notes

## Current Project Status

The project team has been working on the final integration of the real-time transaction processing pipeline.

The main processing jobs are already configured to be automatically submitted to Flink when running:

```bash
docker compose up -d --build
```

This means the system does not require manually submitting the Flink jobs after starting Docker Compose.

## Current Integration State

| Component | Status |
|---|---|
| Kafka topics | Available through Docker Compose |
| Python producers | Implemented |
| Flink aggregation job | Automatically loaded |
| Flink anomaly detection jobs | Automatically loaded |
| Alerts topic | Available |
| DLQ topic | Available |
| Elasticsearch connection | Integrated / under dashboard refinement |
| Kibana dashboard | In refinement |
| Test cases | Defined |
| GitHub Wiki documentation | In progress |

## Documentation Strategy

The repository had documentation spread across different folders and files. The Wiki centralizes the most important project information in one place.

The Wiki should include:

- How the system works.
- How to run the system.
- How to validate each requirement.
- How Kafka topics are structured.
- How Flink jobs process events.
- How Elasticsearch and Kibana are used.
- How tests are executed.
- Common errors and solutions.

## Final Pending Work

| Area | Pending Task |
|---|---|
| Dashboard | Refine Kibana dashboard |
| Persistence | Confirm real data is reflected in Elasticsearch |
| Testing | Execute functional, error handling and performance tests |
| Documentation | Complete and organize GitHub Wiki |
| Presentation | Prepare demo flow and evidence screenshots |

## Recommended Demo Flow

1. Start Docker Compose.
2. Show running containers.
3. Show Kafka UI topics.
4. Show Flink UI jobs.
5. Run ONLINE and POS producers.
6. Show messages in `transactions-online` and `transactions-pos`.
7. Show aggregated results in `transactions-aggregated`.
8. Show alerts in `alerts`.
9. Show DLQ behavior if tested.
10. Show Elasticsearch / Kibana dashboard.