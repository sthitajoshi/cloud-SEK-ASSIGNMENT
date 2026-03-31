# Step 6: Observability, Alerting, and Integration Testing

## Rationale

A pipeline with no observability is a pipeline that fails silently in production. This step adds CloudWatch dashboards, alarms, and a test harness. I'm keeping this as a separate prompt because it touches every layer and the agent should be building it with full knowledge of all the component names established in prior steps.

The most important alarms are:
1. **Kinesis Iterator Age** — if Lambda can't drain the stream fast enough, iterator age grows. A spike above 5 minutes means we're falling behind.
2. **DLQ depth** — any message in the DLQ means data was dropped. Alert immediately.
3. **Report generator failure** — a failed daily report is a high-priority business failure.
4. **SES bounce rate** — if bounce rate crosses 5%, AWS may pause sending.

For the integration test, I need a script that simulates the full burst scenario (100k events in 60 seconds) and verifies the pipeline processes all of them. This is the acceptance test the agent would run before declaring the system production-ready.

---

### Prompt

Implement the **observability and integration testing layer** as the final step. All previous modules (ingestion, processing, reporting, delivery) are deployed. Reference all resources by name/data source.

**Deliverables:**

1. **Terraform module** (`modules/observability/main.tf`, `variables.tf`, `outputs.tf`) that provisions:

   - **CloudWatch Dashboard** `dns-pipeline-ops` with widgets:
     - Line chart: Kinesis `GetRecords.IteratorAgeMilliseconds` (p99) over 24h.
     - Number widget: Lambda `dns-log-processor` error rate (last 1h).
     - Number widget: SQS `dns-processor-dlq` `ApproximateNumberOfMessagesVisible`.
     - Number widget: SQS `dns-email-dispatcher` invocation count (last 24h — report delivery confirmation).
     - Line chart: Custom metric `DNSLogPipeline/RecordsProcessed` over 24h.

   - **CloudWatch Alarms** (all alarm actions → SNS topic `dns-pipeline-alerts`, ARN output as variable `var.alerts_sns_arn` — operators subscribe manually):
     - `KinesisIteratorAgeTooHigh`: `GetRecords.IteratorAgeMilliseconds` p99 > 300000 ms (5 min) for 2 consecutive 1-minute periods. Severity: WARNING.
     - `ProcessorDLQNotEmpty`: SQS `ApproximateNumberOfMessagesVisible` on `dns-processor-dlq` > 0 for 1 period. Severity: CRITICAL.
     - `ReportGeneratorFailed`: Lambda `dns-report-generator` errors > 0 in any 5-minute window. Severity: CRITICAL.
     - `EmailDispatcherFailed`: Lambda `dns-email-dispatcher` errors > 0 in any 5-minute window. Severity: HIGH.
     - `KinesisThrottled`: Kinesis `WriteProvisionedThroughputExceeded` > 100 in any 1-minute window. Severity: WARNING (on-demand should self-resolve, but alert so we notice).

   - **SNS topic** `dns-pipeline-alerts` with output `alerts_topic_arn`.

2. **Integration test script** (`tests/integration_test.py`) that:
   - **Phase 1 — Baseline test:** Sends 5,000 synthetic DNS log events to the ingestor HTTP endpoint over 60 seconds (steady rate: ~83 events/second). Uses Python `threading` or `asyncio` to send concurrently.
   - **Phase 2 — Burst test:** Sends 100,000 synthetic DNS log events to the ingestor HTTP endpoint over 60 seconds (burst rate: ~1,667/second). Measures actual throughput achieved and logs it.
   - **Phase 3 — Drain verification:** After the burst, polls the Kinesis `GetRecords.IteratorAgeMilliseconds` CloudWatch metric every 30 seconds for up to 15 minutes. Asserts that iterator age returns to < 1,000 ms (1 second) within 15 minutes, confirming the pipeline has fully drained.
   - **Phase 4 — DLQ check:** After drain, checks both SQS DLQ queues (`dns-processor-dlq` and the Kinesis DLQ S3 path) for any objects/messages. Asserts count = 0. If any DLQ events exist, downloads and prints the first 3 for debugging.
   - **Reporting:** Prints a final summary table:
     ```
     PHASE          | EVENTS SENT | EVENTS CONFIRMED | DROP RATE | DURATION
     Baseline       | 5,000       | 5,000            | 0.00%     | 60.1s
     Burst          | 100,000     | 100,000          | 0.00%     | 61.3s
     Drain          | —           | —                | —         | 4m 22s
     DLQ Check      | —           | 0 in DLQ         | —         | —
     ```
   - Exits with code 0 if all assertions pass, code 1 if any fail.

3. **Synthetic event generator** (`tests/generate_events.py`) — a helper module used by the integration test that produces realistic DNS log events:
   - Query names drawn from a list of 1,000 realistic domains (mix of CDNs, SaaS, social media, enterprise domains).
   - Source IPs randomly sampled from `10.0.0.0/8` private range.
   - Timestamps: current UTC time (not fixed).
   - `latency_ms`: random integer 1–500 ms.
   - `response_code`: weighted random — 85% `NOERROR`, 10% `NXDOMAIN`, 5% `SERVFAIL`.

4. **`runbook.md`** (`docs/runbook.md`) documenting:
   - How to manually trigger a report rerun for a specific date (invoke report-generator Lambda with `{"report_date": "YYYY-MM-DD"}`).
   - How to check if the pipeline is behind (read the Kinesis iterator age alarm).
   - How to add/remove email recipients (SSM parameter update command).
   - How to recover from a DLQ event (link to `dns-logs-dlq-*/dlq/` path, command to re-enqueue).
   - How to rotate the SES sender address (update `SES_FROM_ADDRESS` Lambda env var, verify new address in SES console).

**Constraints:**
- The integration test must be runnable with `python tests/integration_test.py --endpoint http://localhost:8080 --region us-east-1` — accept endpoint and region as CLI args.
- The test must NOT require production AWS resources to assert correctness (it reads CloudWatch metrics, but should gracefully skip Phase 3/4 if `--skip-aws-checks` flag is passed — useful for local smoke testing without real infrastructure).
- All CloudWatch alarm thresholds must be configurable as Terraform variables with the defaults I specified above.
