# Test Cases

This page describes the main test cases for validating the VolgaTrace pipeline.

## Functional Tests

| ID | Test Case | Expected Result |
|---|---|---|
| CP-01 | Produce valid ONLINE events | Events are published to `transactions-online` |
| CP-02 | Produce valid POS events | Events are published to `transactions-pos` |
| CP-03 | Validate aggregated output | JSON messages appear in `transactions-aggregated` |
| CP-04 | Validate high amount alert | Alert appears in `alerts` |
| CP-05 | Validate burst alert | Alert appears in `alerts` |
| CP-06 | Validate declined pattern alert | Alert appears in `alerts` |

## Error Handling Tests

| ID | Test Case | Expected Result |
|---|---|---|
| CP-07 | Send malformed messages | Invalid messages are sent to `transactions-dlq` |
| CP-08 | Pipeline continuity after errors | The pipeline continues processing valid events |

## Performance Tests

| ID | Test Case | Expected Result |
|---|---|---|
| CP-09 | Minimum sustained throughput | Combined producers exceed 100 events/sec |
| CP-10 | End-to-end latency | Average latency should meet project target |
| CP-11 | Incremental throughput | System handles increasing event rates |
| CP-12 | Sustained load duration | System remains stable during long execution |

## Useful Commands

Validate ONLINE events:

```bash
docker compose exec kafka kafka-console-consumer.sh --bootstrap-server localhost:9094 --topic transactions-online --from-beginning --max-messages 5
```

Validate POS events:

```bash
docker compose exec kafka kafka-console-consumer.sh --bootstrap-server localhost:9094 --topic transactions-pos --from-beginning --max-messages 5
```

Validate aggregated results:

```bash
docker compose exec kafka kafka-console-consumer.sh --bootstrap-server localhost:9094 --topic transactions-aggregated --from-beginning --max-messages 10
```

Validate alerts:

```bash
docker compose exec kafka kafka-console-consumer.sh --bootstrap-server localhost:9094 --topic alerts --from-beginning --max-messages 10
```

Validate DLQ:

```bash
docker compose exec kafka kafka-console-consumer.sh --bootstrap-server localhost:9094 --topic transactions-dlq --from-beginning --max-messages 10
```