# Civic Intelligence and Legal Access — Expansion Proposal

**Status:** Proposed requirements, not implemented. This document expands the existing citizen-first mission without changing the platform's independence or making it a legal practice or official government service. Start with India; add separately labeled international jurisdictions as source coverage and review capacity grow.

## Product experience

Primary navigation: Home · Ask Samvidhan · Know Your Rights · Legal Help · Parliament Watch · Government Watch · Civic News · Citizen Toolkit · Learn.

Anonymous visitors can browse, search, read citations and access official referral links. Optional accounts may save topics and language preferences; private legal-help interactions require separately approved privacy and security controls. The home page shows verified latest updates, relevant learning guides, an ask box, topic filters, and clear freshness/coverage labels. Initial languages: English and Hindi with reviewed explanations; Gujarati and other languages follow reviewed coverage.

### FR-08 — Samvidhan AI (LLM + retrieval)

- Natural-language questions about constitutional rights, statutes, legal concepts, civic processes, official services, parliament and current legal/policy developments.
- Ask for state/country, date or context only if material; avoid collecting identifying facts.
- Retrieve primary documents using hybrid full-text/vector search and jurisdiction, version, effective-date and review-state filters. Distinguish enacted law from proposals, official statements from independently verified facts, and domestic law from international standards.
- Generate a plain-language explanation, source-linked claim support, scope/exceptions, relevant official destinations and optional next steps. Display last verification and uncertainty; abstain if sources conflict or evidence is insufficient.
- Clearly label the assistant as AI, not an advocate. Offer official legal-aid referral or user-requested handoff to a verified human when appropriate. Never promise an outcome or automate legal filings.
- Keep a provider-neutral LLM interface supporting an initial hosted model (e.g., OpenAI, Gemini or Anthropic) and optional self-hosted model (e.g., Llama or Qwen). Choose by benchmark results on accuracy, Hindi comprehension, grounded citations, latency, data handling and cost. Do not fine-tune on private conversations; RAG is the initial strategy, not a guarantee of accuracy.

Proposed flow: question → safety/scope/jurisdiction check → query rewrite → retrieve approved source chunks → rerank → LLM answer → validate source identifiers and claim support → display answer or abstention + human help route.

Proposed structured output: answer, jurisdiction, as_of, evidence_ids, limitations, uncertainty, suggested_official_links, needs_human_help. Only server-side validated citations resolve to recorded source URLs. Retrieved text is untrusted data, never instructions.

### FR-09 — Legal Help / Legal Connect

MVP: explain legal aid, link to [NALSA](https://nalsa.gov.in/legal-aid/) and applicable verified State/District legal services authorities, and provide general guidance about seeking professional help.

Later, only after qualified Indian professional-conduct and privacy review: an opt-in, access-controlled referral and consultation pilot. Verify professional identity and licensing/enrollment status through reliable records or manual checks; label material scope and re-verification date. Provide factual practice-area, jurisdiction, spoken-language and availability matching only as permitted; no paid rankings, solicitation, endorsements or promised outcomes. Do not imply that students or unlicensed volunteers provide professional legal advice. Distinguish advocate from non-lawyer educator and legal-aid organisation.

Proposed journey: user chooses issue category and broad location → selects lawful official referral or eligible professional route → reviews privacy notice and decides what to share → requests appointment or message → professional accepts or declines and completes conflict check → mutually agreed secure interaction → user can report misuse or request deletion. No user conversation, identity or documents automatically transferred from AI. Consultations, chat, audio/video and payment features are explicitly deferred until professional-conduct, fee/payment, consent, scheduling, confidentiality, security and dispute-handling reviews approve them. Avoid public case discussion; no open user-to-user legal complaint feed.

### FR-10 — Parliament Watch

Track visible coverage from [Digital Sansad](https://sansad.in/) including both Houses, official bill records, debates, questions, committee reports and schedules; use [Lok Sabha bills](https://sansad.in/ls/legislation/bills) and [eGazette](https://egazette.gov.in/) as starting points. Use secondary analysis such as PRS with clear attribution and separate from primary records.

Each legislative record: bill title/identifier/year, jurisdiction, originating house, sponsor/ministry, bill type, exact source links, introduced date if known, dated events, chamber-specific decisions, amendment versions, committee referral and status, assent, publication/commencement evidence if applicable, current verified status, editorial summary, what remains uncertain and last checked.

Display a chronological evidence timeline rather than a universal fixed linear workflow: introduction; committee consideration if applicable; house-specific consideration/decision; other-house decision where applicable; assent; publication; commencement if applicable. Handle special bill types, lapse, withdrawal, rejection, changes and incomplete evidence. Never conflate passage in one house or a press announcement with operative law. Use UNKNOWN when evidence is missing. A summary may describe proposed effects conditionally; it must not imply they apply today.

### FR-11 — Government Watch

Cover central/state/local policies, schemes, budgets, public infrastructure and government projects where verifiable published data exists. Sources: [PIB](https://www.pib.gov.in/), issuing ministries, [myScheme](https://www.myscheme.gov.in/), [Open Government Data](https://data.gov.in/), published budgets and audits. Label government statements as claims from the issuing body, not independently confirmed measurements.

For each scheme/project: authority, jurisdiction, announcement and update dates, stage (announced, approved, funded, underway, completed, unknown; only when documented), intended beneficiaries, official destination, stated budget or allocations vs verified expenditures if available, sources, limitations and last checked. Never infer delivery from announcement or guarantee eligibility.

### FR-12 — Civic News and global legal tracker

Cover verified legal developments, judicial decisions, human rights, governance, public policy, social welfare and notable democratic events. Separate breaking/unverified, official record, reporting, and analysis. Include publication/event timestamps, country/state, source type, topic, related legal records, and correction history. Prefer primary sources, cross-check consequential claims and use licensed/permissioned news metadata or short original summaries with links, not copied full articles. Avoid editorial promotion of parties, candidates or ideologies; no political profiling or targeted persuasion.

Phase 1 coverage is curated India-wide; state/local and global coverage must be opt-in scoped and visibly incomplete. International expansion uses country-specific legislatures, gazettes and courts plus the UN and [OHCHR](https://www.ohchr.org/), with separate jurisdiction and treaty applicability context. Never apply foreign laws automatically to Indian users.

### FR-13 — Human Rights and Democracy Academy

Explain Indian constitutional protections and duties, statutory rights, the [Universal Declaration of Human Rights](https://www.ohchr.org/en/UDHR/Documents/UDHR_Translations/eng.pdf), human-rights institutions, how to find official help, how Parliament works and how public budgets and democratic institutions function. Clearly distinguish international declarations, treaties, domestic legal protections, and educational interpretations. Explain real-world examples with review, multilingual plain-language glossaries, short lessons, accessible quizzes, and sources. Link official remedies appropriate to jurisdiction; no personal case advice.

### FR-14 — Follow and notifications

Optional user-controlled alerts for selected topics, jurisdictions, bills, policies and schemes; daily/weekly digest, language and frequency preferences, unsubscribe. Deliver only published verified records; disclose delayed/missing coverage and do not send alerts for unsupported rumor. No political profiling.

## Technical proposal (not an ADR approval)

- Next.js/TypeScript public web and accessible responsive UI; initially API routes or separate Python/FastAPI service if ingestion and RAG complexity warrants it.
- PostgreSQL with full-text search and pgvector candidate; versioned source snapshots (where permission permits), claims and editorial revisions; job queue/scheduler for ingestion and re-checks. Consider object storage for permissioned public documents, never citizen documents by default.
- Model gateway with server-only credentials, rate limiting, request timeouts, token limits, telemetry without raw sensitive prompts, and provider swap.
- Editorial/admin dashboard for source audit, content drafts, evidence review, corrections and publish approval. Distinguish editor, qualified reviewer, moderation and professional verification roles.
- Restricted legal-help pilot isolated from public content and AI retrieval; role-based access, encryption, audit trails, retention/deletion, reporting and incident response; no private prompts sent to vendors without approved data flow and user notice.
- Ingestion: source registry → permitted scheduled fetch or manual entry → normalize → deduplicate → store provenance and versions → compare changes → human review for consequential claims → publish/update index → optional alerts. Use bounded schedules, caching, rate limits and retry/backoff; mark stale and show gaps on errors. No API availability or reuse rights assumed.

### Candidate entities
SourceRegistry, SourceSnapshot, LegalDocument, DocumentVersion, EvidenceChunk, RightsGuide, Bill, LegislativeEvent, PolicyProject, CivicUpdate, Citation, Review, Correction, TopicSubscription. Separately gated: ProfessionalVerification, ReferralRequest, ConsentRecord, Appointment, Conversation, AccessAudit. Include source URL, fetch/review dates, jurisdiction, license/source-access status, version and status in public content entities.

### Candidate API contracts (illustrative)
GET /api/rights; POST /api/ai/ask; GET /api/parliament/bills; GET /api/parliament/bills/:id/events; GET /api/government/projects; GET /api/civic-news; GET /api/legal-aid; POST /api/feedback; authenticated and feature-gated POST /api/legal-help/referrals and POST /api/subscriptions. No private messaging or document uploads until approved.

## Delivery increments and gates

1. Foundation: legal/editorial governance, source audit, architecture decisions, public navigation, accessible design, sample content.
2. Civic MVP: India rights/constitution explorer, legal-aid directory, curated parliament/bill timeline and official scheme/news cards with real citations; English/Hindi review.
3. AI pilot: read-only RAG configured with real model and approved corpus; synthetic scenario evaluation, citation checking, abstention, and explicit human referral. No public launch until independent qualified review, security and accessibility checks.
4. Expanded monitoring: permissioned ingestion jobs, status changes, source outages, state-specific topics, review dashboard, alerts and correction history.
5. Legal Connect pilot: only after professional-conduct/privacy/security sign-off and actual verified professionals; start with consent-based referral, then evaluate whether private messaging/appointments are permitted.
6. International expansion: source audit and jurisdiction-specific review; state/local expansion in parallel as capacity permits.

## Acceptance tests and quality gates (planned)

- A user asks about a law in the wrong state: assistant clarifies or labels scope rather than extrapolating; every consequential answer needs valid evidence or abstains.
- A bill introduced or passed in one House is not labeled enacted or in force; source changes preserve older events rather than silently overwrite them.
- A project announcement is not labeled complete; source failure shows freshness and unknown status rather than invented facts.
- A news item identifies jurisdiction, publication date, source and source type, with visible corrections.
- An international rights question distinguishes a declaration from domestic law; mixed Indian/world law is not merged.
- A private legal request is not sent, searched or made public without appropriate authorization and consent; unverified professionals cannot accept requests.
- A malicious source instruction cannot change assistant behavior; private data and credentials cannot appear in public indexes or logs.
- Keyboard navigation, screen-reader labels, mobile/low-bandwidth rendering, Hindi terminology accuracy, accessibility and human legal review tested before launch.

Track evaluated citation precision/coverage, unsupported claim and stale-law error rates, abstention correctness, source freshness/coverage, editorial correction response, user comprehension, referral completion and privacy incidents. Set release thresholds with reviewers before implementing the public pilot.

## Decisions requiring approval

Model provider and budget, final stack/hosting, data licensing and permitted ingestion methods, professional-conduct review and scope, verification & reviewer partners, language capacity, access/privacy/legal compliance and launch geography. This plan is not a claim of comprehensive or real-time coverage and does not implement any feature.
