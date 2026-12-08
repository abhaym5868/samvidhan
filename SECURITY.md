# Security and Vulnerability Reporting

**Status:** Pre-launch. No production service exists.

Do not publish exploits, credentials, personal data or sensitive incident details in public GitHub issues. GitHub's private vulnerability reporting should be enabled before the public launch; a dedicated security contact will be published then.

## Baseline controls planned
- Minimal collection and retention of personal information; encryption in transit and at rest where applicable
- Secrets managed outside git; dependency scanning and least-privilege access
- Rate limits, input validation, authorization checks and auditability
- Protection from prompt injection, citation laundering and malicious uploaded documents
- Separation between untrusted retrieved content and system instructions
- No autonomous government filings, messages or disclosures without explicit authorization

Before deploying features handling sensitive data, complete threat modeling and a privacy review.
