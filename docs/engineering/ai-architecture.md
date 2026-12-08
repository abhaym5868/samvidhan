# AI Architecture and Safety — Future Research

**AI is not part of the initial MVP commitment.**

## Proposed retrieval pipeline
1. Curate authorized, current, verifiable primary sources.
2. Store metadata: issuing body, jurisdiction, effective/reviewed dates, document identity and version.
3. Index chunks while retaining exact source provenance.
4. Retrieve with jurisdiction/date filters and relevance checks.
5. Generate plain-language answers with direct citations and uncertainty disclosure.
6. Validate citations; refuse unsupported definitive conclusions and route complicated cases to human legal help.
7. Evaluate real anonymized scenarios reviewed by qualified experts.

## Evaluation
Test for hallucinated Articles/cases, superseded provisions, central/state route confusion, RTI exemptions, wrong deadlines, misleading legal certainty, prompt injection, leaked private data, and language-specific errors.

## Tool use boundaries
No uncontrolled external filing, emailing public authorities, data sharing, or autonomous case management. Explicit human approval for every consequential external action. No secret, private or personal content in training datasets without a lawful and documented basis.

## Transparency
Identify AI-generated content, display source links and last verification, provide corrections, explain limitations and avoid calling the system a lawyer.
