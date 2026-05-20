# Performance Report

## Objective

This page documents the performance evaluation of the VolgaTrace streaming pipeline.

It covers:

- Throughput (events/sec)
- End-to-end latency
- System stability under load

---

## Throughput Measurement

### Expected Requirement

The system must sustain:

```text
≥ 100 events per second (combined producers)
```

### Measurement Method

Throughput is measured using logs from:

- producer_online.py
- producer_pos.py

Each producer prints:

```text
tasa_real=XX.X ev/s
```

### Result Interpretation

| Metric | Expected |
|---|---|
| ONLINE | ~50–60 ev/s |
| POS | ~50–60 ev/s |
| Total | ≥100 ev/s |

---

## Latency Measurement (R2.7)

### Formula

End-to-end latency:

```text
latency = now - produced_at
```

Where:

- produced_at = timestamp in producer
- now = time when data appears in output (Kafka / Elasticsearch)

---

## Measurement Points

Latency is measured at:

- Kafka output topics
- alerts topic (best for low latency)
- Elasticsearch ingestion time

---

## Window Consideration

Important:

- `transactions-aggregated` uses 1-minute tumbling windows
- This adds intentional delay

So it is NOT valid for real-time latency benchmarks.

---

## Expected Result

| Metric | Target |
|---|---|
| Avg latency | < 3 seconds |
| Max latency | < 5 seconds |
| Pipeline stability | No failures |

---

## Conclusion

The system meets streaming performance requirements when:

- Producers sustain 100+ events/sec
- Flink processes continuously without backlog
- Alerts are generated in near real-time