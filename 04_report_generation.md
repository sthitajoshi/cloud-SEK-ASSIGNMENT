# Step 4: Report Generation (PDF, HTML, JSON)

## Rationale

This is the most templating-heavy step. I'm separating report generation from delivery deliberately — they have different failure modes and retry needs. A report generation failure should not prevent a previously-generated report from being re-sent, and vice versa.

The report generator is a Lambda function triggered by EventBridge (cron). It runs the Athena queries from Step 3, waits for results using a polling loop (Athena is async), then renders three output formats. 

For PDF generation inside Lambda, the common agent mistake is to reach for headless Chrome (Puppeteer/Playwright) — this creates a massive Lambda layer (>200 MB), costs more memory, and often fails on ARM. The correct approach is `WeasyPrint` (pure Python, renders HTML→PDF without a browser) or `fpdf2`. I'm specifying WeasyPrint explicitly and providing font constraints to avoid the agent trying to load system fonts that don't exist in the Lambda runtime.

The HTML report is the source of truth — PDF is rendered from the HTML. JSON is a structured version of the same Athena result data. This "render once, export three ways" approach keeps the logic DRY.

Reports are uploaded to S3 with a `Content-Disposition` header and a pre-signed URL is NOT used (pre-signed URLs expire). Instead, reports land in a public-read-via-CloudFront S3 bucket with a permanent path. CloudFront adds a stable domain. This satisfies the "accessible for months to years" requirement within budget.

---

### Prompt

Implement the **report generation layer**. The processing layer (Athena, Glue, S3 bucket `dns-logs-processed-{account_id}`) is already deployed. Reference existing resources via Terraform data sources.

**Architecture:**
`EventBridge Cron (23:59 UTC daily) → Lambda (report-generator) → Athena → S3 (report bucket, public via CloudFront)`

**Deliverables:**

1. **Terraform module** (`modules/reporting/main.tf`, `variables.tf`, `outputs.tf`) that provisions:
   - S3 bucket `dns-logs-reports-{account_id}`:
     - Public access NOT blocked at the bucket level (CloudFront needs it).
     - Bucket policy: allow `s3:GetObject` only from the CloudFront Origin Access Control (OAC), deny all other public access.
     - Versioning enabled. No lifecycle expiration (reports must persist indefinitely).
   - CloudFront distribution:
     - Single origin: the reports S3 bucket using OAC (not legacy OAI).
     - Default cache behavior: `CachingOptimized` policy, HTTPS-only, redirect HTTP to HTTPS.
     - Price class: `PriceClass_100` (US/EU only — cheapest).
     - Output the CloudFront domain name as a Terraform output `report_base_url`.
   - Lambda function `dns-report-generator` (Python 3.11, 1024 MB, 300s timeout):
     - Layer containing `weasyprint`, `boto3` (already in runtime), `jinja2`. Package this as a Lambda layer zip.
     - EventBridge rule: `cron(59 23 * * ? *)` UTC, targeting this Lambda.
     - IAM role: `athena:StartQueryExecution`, `athena:GetQueryExecution`, `athena:GetQueryResults` on workgroup `dns-pipeline`; `s3:GetObject` on `dns-logs-processed-*`; `s3:PutObject`, `s3:PutObjectAcl` on `dns-logs-reports-*`; `glue:GetDatabase`, `glue:GetTable`.

2. **Lambda function code** (`lambda/report_generator/handler.py`) that:
   - Determines `report_date` as `today - 1 day` (UTC) unless overridden by the event payload key `report_date` (format `YYYY-MM-DD`) — allows manual reruns.
   - Runs the three Athena queries from `queries/daily_report.sql` (parameterized with `report_date`). Use the `start_query / poll` pattern with a 5-second sleep between polls. Timeout after 120 seconds; raise an exception if Athena hasn't returned results.
   - Assembles a Python dict `report_data` with keys: `report_date`, `top_resolutions` (list of `{query_name, count}`), `total_resolutions` (int), `resolution_origins` (list of `{source_ip, count}`), `generated_at` (ISO8601 UTC timestamp).
   - Renders **HTML report**: Use Jinja2 to render `templates/report.html.j2`. The template must produce a clean, readable HTML page with a styled table for each section, the pipeline name in the header, and the report date prominent in the title.
   - Renders **PDF report**: Use WeasyPrint to convert the rendered HTML string to PDF bytes. Use only web-safe fonts (`font-family: Georgia, serif` and `font-family: 'Courier New', monospace`) to avoid missing-font errors in the Lambda environment.
   - Renders **JSON report**: `json.dumps(report_data, indent=2)`.
   - Uploads all three files to S3 at paths:
     - `reports/{report_date}/dns_report_{report_date}.html`
     - `reports/{report_date}/dns_report_{report_date}.pdf`
     - `reports/{report_date}/dns_report_{report_date}.json`
     - `ContentType` set correctly for each. `CacheControl: max-age=31536000, immutable` (reports never change once generated).
   - Returns a dict with the three CloudFront URLs: `https://{cloudfront_domain}/reports/{report_date}/dns_report_{report_date}.{ext}`.

3. **Jinja2 template** (`lambda/report_generator/templates/report.html.j2`) with:
   - A clean, professional layout. Inline CSS only (no external stylesheets — WeasyPrint must work offline).
   - Sections: "Executive Summary" (total resolutions, report date), "Top DNS Resolutions" (table: rank, query name, count), "Resolution Origins" (table: rank, source IP, request count).
   - Footer with generation timestamp and pipeline name.

4. **Layer build script** (`lambda/report_generator/build_layer.sh`) that installs `weasyprint` and `jinja2` into `layer/python/` and zips it to `report_layer.zip`.

**Constraints:**
- WeasyPrint must render entirely from the in-memory HTML string. Do NOT write temp files to `/tmp` for the HTML before rendering.
- The EventBridge rule must have a retry policy: 2 retries, 3600s maximum event age.
- Do NOT generate pre-signed S3 URLs anywhere in this module. All report links must go through CloudFront.
- The Lambda must handle the case where Athena returns zero rows (e.g., no logs on that day) gracefully: generate a report that states "No data available for {report_date}" rather than crashing.
