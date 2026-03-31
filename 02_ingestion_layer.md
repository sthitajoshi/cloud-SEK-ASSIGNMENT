# Step 2: Ingestion Layer Implementation

## Rationale

Now that the architecture is locked, I implement the ingestion layer in isolation. This is the most latency-sensitive part of the system — it's the front door that must never drop data. I'm keeping this prompt scoped to just the ingestor so the agent can't introduce dependencies on components that don't exist yet.

The key engineering decision here is using Amazon Kinesis Data Streams (not Kinesis Firehose for the ingest side) with on-demand capacity mode. On-demand mode automatically scales shard count during the burst window without manual intervention, and the cost model charges per GB throughput rather than per provisioned shard-hour. At 100k events/sec × ~1KB average payload, that's ~100 MB/sec burst — on-demand handles this gracefully.

I'm explicitly telling the agent to use the Kinesis Producer Library (KPL) with aggregation enabled. Aggregated records pack multiple small log events into a single Kinesis record, dramatically reducing the PUT request count (and cost) at high throughput. Most agents forget this optimization.

I'm also requiring a dead-letter path so no event is silently dropped — a DLQ S3 bucket for any record that fails after retries.

---

### Prompt

Using the architecture we defined in the ADR, implement the **ingestion layer** only. Do not implement the processing, storage, or reporting layers yet.

**Context from ADR:** The ingestion path is:
`DNS Log Source → Kinesis Data Streams (on-demand) → (downstream consumer picks up from here)`

**Deliverables for this step:**

1. **Terraform module** (`modules/ingestion/main.tf`, `variables.tf`, `outputs.tf`) that provisions:
   - A Kinesis Data Stream named `dns-logs-stream` in on-demand capacity mode.
   - An S3 bucket named `dns-logs-dlq-{account_id}` for dead-letter events (failed records after max retries). Enable versioning and a lifecycle rule to transition objects to S3 Glacier after 90 days.
   - IAM role `dns-ingestor-role` with least-privilege permissions: `kinesis:PutRecord`, `kinesis:PutRecords` on only the `dns-logs-stream`, and `s3:PutObject` on only the DLQ bucket.
   - All resources tagged with `Project = "dns-log-pipeline"` and `Environment = var.environment`.

2. **Python ingestor script** (`ingestor/producer.py`) that:
   - Accepts log events as JSON from stdin (one JSON object per line) OR from a configurable HTTP POST endpoint (Flask, port 8080).
   - Uses `boto3` with the `PutRecords` API (batch of up to 500 records per call) to write to Kinesis.
   - Uses the `source_ip` field as the partition key so logs from the same source land on the same shard (preserves ordering per source).
   - On `ProvisionedThroughputExceededException` or partial batch failures: implements exponential backoff with jitter (base 100ms, max 5s, up to 5 retries), then writes failed records to the DLQ S3 bucket as `dlq/YYYY/MM/DD/HH/{uuid}.json.gz`.
   - Logs metrics to stdout: events_sent, events_failed, batch_count, p99_latency_ms.

3. **A `README.md`** for this module explaining:
   - How to deploy with Terraform.
   - How to run the producer locally for testing.
   - How to simulate a burst (provide a one-liner bash command using `seq` and `jq` to generate 100k synthetic log events and pipe them to the producer).

**Constraints:**
- Python 3.11+. Use only stdlib + boto3 + flask. No other dependencies.
- Terraform >= 1.5. No deprecated resources.
- Do NOT hardcode AWS account ID, region, or credentials anywhere. Use variables and environment variables.
- The HTTP endpoint must validate that incoming JSON contains at minimum: `timestamp`, `query_name`, `source_ip`, `resolved_ip`. Reject malformed events with HTTP 400 and log the rejection reason — do not silently drop them.
