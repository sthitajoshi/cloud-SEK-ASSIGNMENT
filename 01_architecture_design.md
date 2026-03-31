# Step 1: System Architecture Design

## Rationale

Before writing a single line of code, the AI agent must commit to a specific, cost-aware architecture. A generic "use Kafka + Elasticsearch" answer would immediately blow the $800/month budget. This prompt forces the agent to reason about cost constraints first, traffic patterns second, and only then propose technology choices. I'm asking for a written architecture decision record (ADR) — not code — so I can review and correct the design before any implementation begins.

The 20x spike (5k → 100k logs/sec) is the hardest constraint. Most agents will reach for auto-scaling compute, which is expensive and slow to spin up. The correct answer is to absorb the spike in a managed queue (near-zero marginal cost) and drain it at a steady rate. This prompt is designed to surface that reasoning explicitly.

---

### Prompt

You are a senior DevOps architect. I need you to design — not implement yet, only design — a log processing pipeline on AWS that satisfies every constraint below. Respond with a written Architecture Decision Record (ADR): chosen services, why each was selected, what was rejected and why, and a line-item monthly cost estimate that totals under $800 USD.

**Hard Requirements:**

1. **Ingestion:** Accept DNS log events at a sustained 5,000 events/second baseline. Must handle instantaneous bursts to 100,000 events/second for up to 10 minutes per day without dropping a single event or creating a processing backlog that outlasts the burst window.

2. **Payload:** Each log contains: timestamp, DNS query name, query type (A/AAAA/MX/etc.), resolved IP, source IP, destination IP, response code, latency_ms, and arbitrary metadata (key-value pairs, max 2 KB per event).

3. **Processing & Storage:** Events must be parsed, enriched if needed, and indexed so they are queryable (filter by source IP, query name, time range, response code).

4. **Reporting:** A daily job runs at 23:59 UTC and generates a report covering the prior 24 hours with: top DNS resolution counts by query name, total resolution count, and a breakdown of resolution origins (source IPs / CIDR groups). The report must be produced in three formats: PDF, HTML, and JSON.

5. **Delivery:** Reports are emailed to a configurable list of recipients with all three files attached. The attached files must also be accessible via stable, non-expiring links (or links that are renewable automatically) for months to years.

6. **Budget:** Hard cap of $800/month total for this pipeline. List every service and its estimated monthly cost.

**Constraints you must respect:**
- Do NOT propose managed Kafka (MSK) — it is too expensive for this budget.
- Do NOT propose Elasticsearch Service (OpenSearch managed) at production scale — cost-prohibitive.
- Prefer serverless or consumption-based pricing wherever burst capacity is needed.
- The solution must be on AWS (preferred) or GCP. No hybrid multi-cloud.

**Your ADR must include:**
- A named architecture (give it a short codename).
- A diagram described in text (e.g., "Ingestor → SQS → Lambda → S3 → Athena").
- Service-by-service cost breakdown (show your math: unit price × estimated usage = monthly cost).
- Explicit explanation of how the burst window is handled without data loss.
- Explicit explanation of how report links remain accessible long-term.
- A list of at least two alternative approaches you considered and why you rejected them.

Do not write any code yet. Output only the ADR.
