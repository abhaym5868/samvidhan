# Product Requirements — Draft v0.1

## Functional requirements

### FR-01 Constitution explorer
Search/browse current constitutional text by Part, Article and Schedule; include provenance, language, amendment context, historical comparison where licensed and verified, and accessible plain-language explanation.

### FR-02 Everyday-rights knowledge
Organize by real-life problem (police interactions, employment, school, consumers, discrimination, housing, digital safety, healthcare). Each page identifies applicable law, scope, limitations, jurisdiction, last review, responsible authority and official sources.

### FR-03 RTI centre
Explain RTI eligibility, scope, exceptions, fees, public authority identification, central versus state routes, relevant response/appeal procedures and sources. Offer editable, downloadable drafts and guides, not unauthorized automated filing.

### FR-04 Citizen action toolkit
Provide complaint route navigation, example formats, official destinations and legal-aid references; distinguish an RTI information request from a service grievance, police report or court process.

### FR-05 Scheme and services directory
Curate official government scheme/service links; label eligibility information by location, validity, issuing authority and verification date. Do not guarantee eligibility.

### FR-06 Verified awareness
Explain legal changes, public notices, institutional functions, published budgets and policies with sources. Separate reported fact, interpretation, uncertainty and explanatory analysis.

### FR-07 Optional AI assistant (future)
Answers only from supported, current sources with linked citations. Show appropriate uncertainty and escalation to legal professionals, and never fabricate authority or procedure.

### FR-08–FR-14 Proposed civic intelligence expansion
See the [expansion specification](civic-intelligence-expansion.md) for detailed acceptance criteria and gates for the LLM assistant (FR-08), legal help (FR-09), Parliament Watch (FR-10), Government Watch (FR-11), civic news (FR-12), human rights and democracy learning (FR-13), and topic follow/alerts (FR-14). These supplement FR-06 and FR-07 and remain proposed, not implemented. Human consultation is contingent on qualified professional-conduct, privacy and security review; current-law and news coverage is explicitly limited to verified sources.

## Nonfunctional requirements
- WCAG 2.2 AA target, keyboard/screen-reader support and inclusive reading levels.
- Mobile-first, low-bandwidth performance; progressive enhancement.
- Content versioning, provenance, review timestamps and correction workflow.
- Strong security, privacy by default, clear retention and deletion policies.
- Transparent language quality; review translations rather than rely only on machine output.
- High-availability and observability targets to be set before launch.

## Representative acceptance criteria
- Users can navigate from a problem description to a relevant source-backed guide.
- No legal deadline/fee/procedure is displayed without jurisdiction and verification context.
- Pages distinguish constitutional, statutory and administrative protections.
- An RTI draft remains editable and is not submitted by the platform without specific implementation approval.
- Content clearly distinguishes official external links from independent guidance.
- Public launch of legal guides requires a defined qualified-review process.

## Open decisions
Final name and domain; content/data licensing; languages at launch; legal advisory process; information-architecture testing; final tech stack; threat model; privacy notices; availability of official APIs.
