# Troubleshooting

## Docker API Error

### Problem

```text
failed to connect to the docker API at npipe:////./pipe/dockerDesktopLinuxEngine
```

### Solution

Open Docker Desktop and wait until Docker is fully running.

Then run:

```bash
docker compose up -d --build
```

---

## Flink Aggregation Job Not Submitted

### Check Logs

```bash
docker compose logs flink-aggregation-job
```

### Expected Output

```text
SQL update statement has been successfully submitted to the cluster:
Job ID: ...
```

If there is no Job ID, the aggregation job was not submitted correctly.

---

## `flink-aggregation-job` Appears as Exited

This is not necessarily an error.

`flink-aggregation-job` is a one-shot submitter. It submits the SQL job to Flink and then stops.

Check logs:

```bash
docker compose logs flink-aggregation-job
```

If a Job ID appears, the job was submitted successfully.

---

## No Messages in `transactions-aggregated`

Check:

1. Kafka is running.
2. Flink JobManager is running.
3. Flink TaskManager is running.
4. The aggregation job appears in Flink UI.
5. The producers are running.
6. At least 1 minute has passed.
7. The topic name is `transactions-aggregated`.

Validation command:

```bash
docker compose exec kafka kafka-console-consumer.sh --bootstrap-server localhost:9094 --topic transactions-aggregated --from-beginning --max-messages 10
```

---

## Timestamp Watermark Error

### Problem

```text
Invalid data type of time field for watermark definition.
The supported precision is from 0 to 3.
```

### Solution

Use `event_timestamp` as `STRING` and create a computed field:

```sql
event_time AS CAST(
    REPLACE(SUBSTRING(event_timestamp, 1, 23), 'T', ' ')
    AS TIMESTAMP(3)
)
```

Then define the watermark using `event_time`:

```sql
WATERMARK FOR event_time AS event_time - INTERVAL '5' SECOND
```

---

## Producer Shows Temporary Kafka Errors

Sometimes the producer may show temporary Kafka errors such as:

```text
NotLeaderForPartitionError
KafkaConnectionError
socket disconnected
```

If the producer continues sending events and the real rate remains stable, this can be treated as a temporary Kafka metadata refresh or reconnection issue.

If the producer stops completely, restart the stack:

```bash
docker compose down -v
docker compose up -d --build
```

Then run the producers again.

---

## PowerShell Activation Error

If PowerShell does not allow activating `.venv`, run:

```bash
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

Then:

```bash
.\.venv\Scripts\Activate.ps1
```

If using CMD, run:

```bash
.venv\Scripts\activate.bat
```