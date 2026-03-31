# review_and_correct.md

## Identified Risk: Pre-Signed S3 URL Hallucination (Expiry Violation)

### The Hallucination

When asked to make report files "accessible via links for months or years," AI agents almost universally generate code that uses **pre-signed S3 URLs**. This is the textbook AWS answer for "give someone a link to an S3 object," and it appears throughout AWS documentation examples.

A typical hallucinated implementation looks like this:

```python
# What the AI wants to write — DO NOT USE
url = s3_client.generate_presigned_url(
    'get_object',
    Params={'Bucket': bucket_name, 'Key': object_key},
    ExpiresIn=31536000  # "1 year" — agent thinks this solves the problem
)
```

The agent often compounds this by setting `ExpiresIn=31536000` (1 year in seconds), reasoning that "1 year is long enough." This appears to satisfy the requirement, but it contains two critical flaws:

1. **Hard expiry ceiling:** AWS pre-signed URLs generated with IAM role credentials (which Lambda uses) expire at the credential's session token expiry — **maximum 12 hours**, regardless of what `ExpiresIn` is set to. The `ExpiresIn=31536000` value is silently capped. An agent confidently writing this code is generating links that expire the same day.

2. **No renewal mechanism:** Even if the agent sets a short expiry and adds a "renewal" Lambda, that Lambda now needs to update every email ever sent — which is impossible. Links delivered in emails are immutable.

This hallucination passes all unit tests (the URL is syntactically valid, the object is accessible immediately after generation) and only fails weeks or months later in production, when an operations engineer tries to pull a report from an old email and gets an `Access Denied` error.

### The Security Flaw Compounding This

Beyond the functional bug, pre-signed URLs with IAM role credentials expose a secondary security issue: the URL contains the `X-Amz-Security-Token` query parameter, which encodes the temporary session token. If that URL is logged (e.g., in CloudWatch, a proxy, or an email gateway), a malicious actor who reads the logs can use that token to authenticate to AWS as the Lambda execution role for its remaining valid lifetime — potentially accessing any resource that role can reach, not just the intended S3 object.

### The Instruction I Added to Prevent This

In **`04_report_generation.md`**, I included this explicit constraint in the Prompt section:

> *"Do NOT generate pre-signed S3 URLs anywhere in this module. All report links must go through CloudFront."*

And in the architecture, I provisioned a **CloudFront distribution with Origin Access Control (OAC)** in front of the reports S3 bucket. CloudFront links:

- Have **no expiry** — they resolve as long as the CloudFront distribution and S3 object exist.
- Contain **no credentials** — they are plain `https://d1234.cloudfront.net/reports/...` URLs, safe to log and share.
- Are **cost-effective** — CloudFront with `PriceClass_100` costs ~$0.0085/GB transfer; for PDF/HTML/JSON reports averaging 2 MB total, serving 100 users/day costs less than $0.05/month.
- **Never appear in IAM logs or security token services**, eliminating the credential-leakage vector entirely.

In **`05_email_delivery.md`**, I reinforced this by instructing the email dispatcher Lambda to:
- Download report files directly from S3 (Lambda-to-S3 in the same region — free, fast, no pre-signing needed).
- Include the CloudFront permanent URLs in the email body for long-term access.
- Attach the files directly to the email for immediate convenience.

This two-channel approach (email attachment for day-of access, CloudFront URL for long-term access) is the correct architecture, and explicitly prohibiting pre-signed URLs in the prompt is what forces the AI agent to implement it correctly rather than defaulting to the hallucinated pattern.
