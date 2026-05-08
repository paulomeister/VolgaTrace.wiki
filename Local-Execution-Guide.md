# Local Execution Guide

This page explains how to run the complete VolgaTrace pipeline locally.

## 1. Requirements

Before running the project, install:

- Docker Desktop
- Python 3.10+
- Git or GitHub Desktop

## 2. Open the Project Folder

Open PowerShell or CMD and run:

```bash
cd C:\University\Github\VolgaTrace
```

## 3. Start Docker Desktop

Make sure Docker Desktop is running before executing Docker commands.

If Docker is not running, this error may appear:

```text
failed to connect to the docker API at npipe:////./pipe/dockerDesktopLinuxEngine
```

Solution:

1. Open Docker Desktop.
2. Wait until Docker is fully running.
3. Run the commands again.

## 4. Clean Previous Containers and Volumes

```bash
docker compose down -v
```

This stops previous containers and removes previous Kafka and Elasticsearch data.

## 5. Start the Full Stack

```bash
docker compose up -d --build
```

This command starts:

- Kafka
- Kafka UI
- Flink JobManager
- Flink TaskManager
- Flink aggregation job
- Flink anomaly detection job
- Elasticsearch
- Kibana

## 6. Verify Running Containers

```bash
docker compose ps
```

Expected services:

```text
kafka
kafka-ui
flink-jobmanager
flink-taskmanager
flink-aggregation-job
flink-anomalies-job
elasticsearch
kibana
```

Important note:

`flink-aggregation-job` and `flink-anomalies-job` may stop after submitting their jobs. This is not necessarily an error. These services work as one-shot submitters.

## 7. Verify the Flink Aggregation Job

```bash
docker compose logs flink-aggregation-job
```

Expected output:

```text
SQL update statement has been successfully submitted to the cluster:
Job ID: ...
```

If a Job ID appears, the aggregation job was submitted successfully.

## 8. Verify the Flink UI

Open:

```text
http://localhost:8081
```

The submitted Flink jobs should appear in the Flink dashboard.

## 9. Create Python Virtual Environment

```bash
py -m venv .venv
```

Activate it:

```bash
.\.venv\Scripts\Activate.ps1
```

If PowerShell blocks activation, run:

```bash
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

Then activate the environment again:

```bash
.\.venv\Scripts\Activate.ps1
```

If using CMD instead of PowerShell, use:

```bash
.venv\Scripts\activate.bat
```

## 10. Install Python Dependencies

```bash
py -m pip install -r requirements.txt
```

## 11. Run the ONLINE Producer

Open a new terminal:

```bash
cd C:\University\Github\VolgaTrace
.\.venv\Scripts\Activate.ps1
python producers\producer_online.py --rate 60
```

This producer sends events to:

```text
transactions-online
```

Leave this terminal running.

## 12. Run the POS Producer

Open another terminal:

```bash
cd C:\University\Github\VolgaTrace
.\.venv\Scripts\Activate.ps1
python producers\producer_pos.py --rate 60
```

This producer sends events to:

```text
transactions-pos
```

Leave this terminal running.

Running both producers with `--rate 60` helps ensure the combined throughput exceeds 100 events per second.

## 13. Wait One Minute

The aggregation job uses a 1-minute tumbling window.

Wait at least 60 seconds before checking the aggregated output.

## 14. Validate Aggregated Results

```bash
docker compose exec kafka kafka-console-consumer.sh --bootstrap-server localhost:9094 --topic transactions-aggregated --from-beginning --max-messages 10
```

Expected output example:

```json
{
  "window_start": "2026-05-08 19:15:00.000",
  "window_end": "2026-05-08 19:16:00.000",
  "channel": "ONLINE",
  "currency": "COP",
  "merchant_category": "clothing",
  "transaction_count": 343,
  "approved_count": 275,
  "rejected_count": 62,
  "pending_count": 6,
  "distinct_city_count": 295,
  "distinct_card_count": 163,
  "avg_amount": 299.30,
  "min_amount": 6.19,
  "max_amount": 18879.84,
  "total_amount": 102660.90
}
```

If JSON messages appear in `transactions-aggregated`, the aggregation job is working correctly.

## 15. Useful Interfaces

| Tool | URL |
|---|---|
| Kafka UI | `http://localhost:8080` |
| Flink UI | `http://localhost:8081` |
| Elasticsearch | `http://localhost:9200` |
| Kibana | `http://localhost:5601` |

## 16. Stop the Stack

To stop containers without deleting volumes:

```bash
docker compose down
```

To stop containers and delete volumes:

```bash
docker compose down -v
```