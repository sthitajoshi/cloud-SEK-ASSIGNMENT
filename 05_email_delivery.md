# Step 5: Report Email Delivery

## Rationale

Email delivery is the final mile and a separate Lambda because it has a fundamentally different failure profile from report generation. If SES throttles or a recipient address bounces, I don't want to re-run the Athena queries and re-generate the reports. The report generation Lambda writes to S3 and fires an SNS event; this Lambda picks up that event and handles delivery.

Using SES for email is the obvious and correct choice here. SES costs $0.10/1000 emails — for a daily report to ≤100 recipients, that's essentially free. The key constraint is that SES in sandbox mode only sends to verified addresses, so the Terraform must include the SES configuration set and I need to instruct the agent to handle the sandbox/production distinction.

For attachments: attaching files to SES emails directly works up to 10 MB total. PDF + HTML + JSON for a daily DNS report should be well under that. However, I'm also including the CloudFront links in the email body as the durable access mechanism — the attachments are for convenience, the links are for longevity.

The recipient list must be stored in SSM Parameter Store (not hardcoded in Lambda env vars) so it can be updated without redeploying Lambda.

---

### Prompt

Implement the **email delivery layer**. The reporting layer (S3 reports bucket, CloudFront distribution, report-generator Lambda) is already deployed.

**Architecture:**
`Report Generator Lambda → SNS Topic (report-ready) → Lambda (email-dispatcher) → SES → Recipients`

**Deliverables:**

1. **Terraform module** (`modules/delivery/main.tf`, `variables.tf`, `outputs.tf`) that provisions:
   - SNS topic `dns-report-ready`.
   - Lambda function `dns-email-dispatcher` (Python 3.11, 256 MB, 60s timeout):
     - SNS trigger from `dns-report-ready`.
     - IAM role: `sns:Subscribe` (already triggered), `ses:SendRawEmail`, `ssm:GetParameter` on path `/dns-pipeline/recipients`, `s3:GetObject` on `dns-logs-reports-*`.
   - SSM Parameter `name = /dns-pipeline/recipients`, type `StringList`, value = `var.initial_recipients` (comma-separated email addresses). Mark as not sensitive (recipients list is not a secret).
   - SES Configuration Set `dns-pipeline-emails` with:
     - Engagement tracking disabled (no pixel tracking — privacy-respecting).
     - Bounce and complaint handling: SNS topic `dns-email-events` for notifications.
   - SNS topic `dns-email-events` for bounce/complaint notifications (output the ARN — operators subscribe manually).
   - Output `sns_topic_arn` (report-ready topic) so the report-generator Lambda can publish to it.

2. **Update to report-generator Lambda** (`lambda/report_generator/handler.py` — append only, show the diff):
   - After successful S3 upload, publish a message to the `dns-report-ready` SNS topic.
   - Message payload (JSON): `{ "report_date": "YYYY-MM-DD", "urls": { "html": "...", "pdf": "...", "json": "..." }, "generated_at": "ISO8601" }`.
   - SNS topic ARN read from Lambda environment variable `REPORT_READY_TOPIC_ARN`.

3. **Email dispatcher Lambda code** (`lambda/email_dispatcher/handler.py`) that:
   - Parses the SNS message body to extract `report_date`, `urls`, and `generated_at`.
   - Reads the recipient list from SSM Parameter `/dns-pipeline/recipients` (cache in Lambda global scope to avoid re-fetching on warm invocations).
   - Downloads all three report files from S3 (using the S3 paths derived from `report_date`, NOT the CloudFront URLs — direct S3 access is faster and free from Lambda in the same region).
   - Constructs a `MIME Multipart` email with:
     - **Subject:** `DNS Pipeline Daily Report — {report_date}`
     - **HTML body:** A brief, professional email body explaining the report, listing the three CloudFront links for long-term access, and noting the three files are attached.
     - **Plain-text body:** Same content as HTML body, no formatting (required for email clients that prefer plain text).
     - **Attachments:** All three files attached with correct MIME types (`application/pdf`, `text/html`, `application/json`) and `Content-Disposition: attachment; filename="dns_report_{report_date}.{ext}"`.
   - Sends via `boto3` SES `send_raw_email` using the configuration set `dns-pipeline-emails`.
   - On success: logs recipient count and message IDs. On SES failure: raises the exception (Lambda retries twice via SNS retry policy).
   - The `From` address is read from environment variable `SES_FROM_ADDRESS`. This address must be SES-verified (add a comment in the code explaining this requirement).

4. **`README.md`** for this module covering:
   - How to verify the sender address in SES.
   - How to move SES out of sandbox mode (link to AWS docs, don't write the steps — they change).
   - How to update the recipient list via AWS CLI: `aws ssm put-parameter --name /dns-pipeline/recipients --value "a@x.com,b@x.com" --overwrite`.

**Constraints:**
- Do NOT use SES `send_email` (simple API). Use `send_raw_email` with MIME construction — it's the only way to include both HTML body and file attachments in one call.
- Total email size (body + attachments) must not exceed 10 MB. Add a guard in Lambda: if combined attachment size exceeds 9 MB, send the email with links only (no attachments) and log a warning.
- No hardcoded email addresses anywhere in code or Terraform. Recipients only from SSM.
- Lambda must use `email.mime` from Python stdlib only. No third-party email libraries.
