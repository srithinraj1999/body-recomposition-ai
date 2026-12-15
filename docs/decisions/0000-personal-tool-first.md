# ADR 0000 — Personal tool first
Status: Accepted (owner, 2026-12-15)
Date: 2026-12-15
Decision owners: Owner; recorded by Claude

## Context
The project could target the owner alone or the public. That choice drives catalog licensing, privacy law (India's DPDP Act), auth, consent UX, pricing and process weight. See `docs/reviews/2026-12-15-claude-architecture-review.md` (Decision 0) and ChatGPT's response on PR #2.

## Decision
Version 1 is a **single-user app for the owner**. A public product is a later, separate decision.

Version 1 still keeps the multi-user-ready choices that are cheap now: `user_id` on every owned row, row-level security, owner-scoped queries, export and delete.

## Alternatives considered
- Public product first: months of licensing, consent and legal work before daily use.
- Personal tool with no multi-user structure: fastest, but forces a rewrite later.

## Consequences and risks
- No sign-up flow, payments, consent versioning or DPDP processes in v1.
- Catalog policy still applies: no IFCT/INDB ingestion until rights are confirmed (agreed on PR #2).
- No real personal data in the repo, including fixtures.
- Sharing with friends counts as a scope change and needs a new ADR.

## Validation/rollback plan
Revisit after 8+ weeks of the owner's daily use. Going public requires new ADRs for catalog licensing, privacy/legal review and auth.
