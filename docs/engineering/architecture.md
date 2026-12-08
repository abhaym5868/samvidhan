# Technical Architecture — Proposal, Not Decision

## Candidate implementation
- **Web:** Next.js + TypeScript, semantic HTML, Tailwind CSS and reusable accessible components.
- **API:** Next.js server routes initially, with a separate service (e.g. FastAPI) only when justified.
- **Database:** PostgreSQL for content metadata, source provenance, revisions and (if introduced) non-sensitive account data.
- **Search:** PostgreSQL full-text search to start; Meilisearch or equivalent only when proven necessary.
- **AI later:** retrieval over approved source corpus, possibly pgvector, backed by grounded citations, evaluation and review.
- **Content:** editorial CMS or versioned Markdown, chosen after evaluating legal review/version history.
- **Infrastructure:** low-cost deploy, staging, CI, backups, secret management and observability.

## Proposed modules
1. Public web experience (mostly usable anonymously).
2. Constitution/legal content ingestion and provenance pipeline.
3. Structured, dated, jurisdiction-scoped guide publishing workflow.
4. RTI/complaint draft generation with user-controlled storage.
5. Official service/link registry.
6. Optional AI retrieval and evaluation subsystem.

## Data design requirements
Each legal assertion must be traceable to a dated primary source. Separate source text from explanation and translation. Preserve version history, corrections and reviewer decisions. Never silently overwrite prior legal interpretations.

## Architecture decision records needed
ADR-001 frontend, ADR-002 content management, ADR-003 search, ADR-004 licensing/source ingestion, ADR-005 privacy and account model, ADR-006 AI evaluation and governance.

## Security
Threat model before accepting uploads, accounts or personal-case details. Minimize server-side storage of RTI drafts and sensitive data; synthetic fixtures only in tests.
