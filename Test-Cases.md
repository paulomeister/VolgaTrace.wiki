<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Test Cases</h1><h2>Objective</h2><p>This page defines and organizes the test cases used to validate the VolgaTrace real-time transaction processing pipeline.</p><p>The tests are grouped into three main blocks:</p><ol><li><p>Functional tests</p></li><li><p>Error handling tests</p></li><li><p>Performance tests</p></li></ol><p>These tests validate that the system receives events, processes data, emits results to the correct Kafka topics, handles invalid messages, maintains acceptable throughput and latency, and preserves pipeline stability under sustained load.</p><hr><h1>Test Blocks</h1>
Block | Purpose | Test Cases | General Idea
-- | -- | -- | --
Functional tests | Validate expected behavior with correct data | CP-01 to CP-06 | Confirm that producers publish events, Flink generates aggregations, and anomaly rules emit alerts
Error handling tests | Validate resilience against invalid data | CP-07 to CP-08 | Confirm that invalid messages are isolated in the DLQ without stopping the pipeline
Performance tests | Validate throughput, latency, persistence and stability | CP-09 to CP-12 | Measure minimum throughput, end-to-end latency, incremental load capacity, sustained load, Elasticsearch persistence, and Kibana visualization

<h3>Suggested Commands</h3><pre><code class="language-bash">python producers\producer_online.py --rate 100 --duration 120
</code></pre><pre><code class="language-bash">python producers\producer_pos.py --rate 100 --duration 120
</code></pre><h3>Expected Volume</h3><pre><code class="language-text">transactions-online  ~12,000 events
transactions-pos     ~12,000 events
TOTAL                ~24,000 events
</code></pre><hr><h1>Evidence to Capture</h1><p>For the final report and presentation, capture evidence of:</p><ol><li><p><code inline="">docker compose ps</code> showing active services</p></li><li><p>Kafka UI showing input and output topics</p></li><li><p>ONLINE producer running with stable real rate</p></li><li><p>POS producer running with stable real rate</p></li><li><p>Flink UI showing submitted jobs and processing metrics</p></li><li><p><code inline="">transactions-aggregated</code> output messages</p></li><li><p><code inline="">alerts</code> output messages</p></li><li><p><code inline="">transactions-dlq</code> messages when invalid data is tested</p></li><li><p>Throughput logs from producers</p></li><li><p>Latency calculation tables or CSV evidence</p></li><li><p>Elasticsearch persisted record counts</p></li><li><p>Kibana dashboards and visualizations</p></li><li><p>Backpressure or degradation evidence during incremental load testing</p></li></ol></body></html><!--EndFragment-->
</body>
</html>