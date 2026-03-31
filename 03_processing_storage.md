# Step 3: Processing and Storage Layer

## Rationale

This prompt handles the consumer side of Kinesis — the Lambda function that reads from the stream, parses and enriches records, and lands them into queryable storage. The critical design choice here is the storage format: Parquet on S3 + Athena, not a running database.

A traditional approach (RDS, DynamoDB, self-managed OpenSearch) would consume most of the budget just on the database. Parquet on S3 with Athena gives us columnar, compressed, partitioned storage for ~$0.023/GB stored + $5/TB scanned. For DNS logs at ~1 KB/event compressed to Parquet, 5k events/sec × 86400 sec/day ≈ 432M events/day ≈ ~50 GB/day uncompressed → ~5 GB/day in Parquet. Monthly storage: ~150 GB × $0.023 = ~$3.45. Query cost is minimal for the daily report.

The Lambda consumer uses Kinesis Trigger with bisect-on-error enabled — if a batch fails, Lambda splits it in half and retries each half separately, isolating poison-pill records instead of blocking the entire shard.

I'm also introducing AWS Glue Data Catalog here (free tier covers our usage) to register the Parquet schema so Athena can query it with standard SQL.

---

### Prompt

Using the architecture from our ADR, implement the **processing and storage layer**. The ingestion layer (Kinesis stream, DLQ bucket, ingestor IAM role) is already deployed. Do not re-create those resources — reference them by name/ARN using Terraform data sources.

**Architecture for this layer:**
`Kinesis Data Stream → Lambda Consumer → S3 (Parquet, partitioned) → Glue Data Catalog → Athena`

**Deliverables:**

1. **Terraform module** (`modules/processing/main.tf`, `variables.tf`, `outputs.tf`) that provisions:
   - S3 bucket `dns-logs-processed-{account_id}` with:
     - Intelligent-Tiering storage class (auto-moves cold objects to cheaper tiers).
     - Lifecycle rule: expire objects older than 365 days.
     - Bucket policy: deny any `s3:PutObject` that does not specify `x-amz-server-side-encryption`.
   - AWS Glue Database `dns_logs_db` and Glue Table `dns_events` with schema:
     `event_date DATE, event_hour INT, timestamp BIGINT, query_name STRING, query_type STRING, resolved_ip STRING, source_ip STRING, destination_ip STRING, response_code STRING, latency_ms INT, metadata STRING`
     Partitioned by `(event_date, event_hour)`.
   - Athena Workgroup `dns-pipeline` with output location `s3://dns-logs-processed-{account_id}/athena-results/` and enforced 1 GB per-query data scan limit (cost guard).
   - Lambda function `dns-log-processor` (Python 3.11, 512 MB, 60s timeout):
     - Kinesis trigger: batch size 1000, bisect-on-error enabled, maximum retry attempts 2, destination on failure → DLQ SQS queue `dns-processor-dlq`.
     - IAM role with least-privilege: read from `dns-logs-stream`, write to `dns-logs-processed-*` S3, `glue:GetTable`, `glue:GetDatabase`, `glue:UpdatePartition`, `glue:CreatePartition`.
   - SQS queue `dns-processor-dlq` for Lambda failures.

2. **Lambda function code** (`lambda/processor/handler.py`) that:
   - Decodes each Kinesis record (base64 → JSON).
   - Validates required fields: `timestamp`, `query_name`, `source_ip`, `resolved_ip`. Logs a warning for invalid records but does NOT raise an exception (avoids poisoning the batch).
   - Buffers decoded records in memory per partition key `(event_date, event_hour)`.
   - At the end of each invocation, writes each partition's records to S3 as Snappy-compressed Parquet using `pyarrow`. File path pattern: `events/event_date=YYYY-MM-DD/event_hour=HH/{uuid}.parquet`.
   - Calls `glue:create_partition` (or `batch_create_partition`) for any new partition, ignoring `AlreadyExistsException`.
   - Emits CloudWatch custom metrics: `RecordsProcessed`, `RecordsFailed`, `PartitionsCreated`, `WriteLatencyMs` under namespace `DNSLogPipeline`.

3. **Lambda deployment packaging** (`lambda/processor/requirements.txt` and a `build.sh` script) that:
   - Installs `pyarrow` into a `package/` directory.
   - Zips `handler.py` + `package/` into `processor.zip`.
   - Outputs the zip path for use in Terraform's `filename` argument.

4. **Athena query file** (`queries/daily_report.sql`) that produces the daily report data:
   - Top 100 query names by resolution count for the given date.
   - Total resolution count for the given date.
   - Top 50 source IPs by request volume (resolution origins).
   - Parameterize by `{report_date}` (substituted at runtime). Use partition pruning (`WHERE event_date = '{report_date}'`) to minimize scan cost.

**Constraints:**
- All S3 writes must use SSE-S3 encryption (`--sse AES256` equivalent in boto3/Terraform).
- Lambda must not import any library not in `requirements.txt` or Python 3.11 stdlib.
- The Athena query must complete under 60 seconds for a single day's partition at full volume (~432M events). Use `LIMIT` clauses to keep result sets small.
- Do NOT use AWS Glue ETL jobs — too expensive. Lambda + pyarrow only.
