# ADR 0002 — V1 architecture decisions D1–D28
Status: Accepted (owner delegated the choice to Claude, 2026-12-15)
Date: 2026-12-15
Decision owners: Owner (delegated: "you take the decision, the best one"); decided and recorded by Claude

## Context
The owner asked nine groups of architecture questions. Claude answered them in `docs/reviews/2026-12-15-claude-lead-architect-answers.md` with a 28-row decision table, then the owner delegated the choice to Claude. ADR 0000 (personal tool first) and ADR 0001 (Python, FastAPI, Jinja2, HTMX, Supabase Postgres, Alembic, Pydantic, pytest) remain in force.

## Decision
All recommendations D1–D28 in that file are accepted as written, with these final choices where the file offered options:

| ID | Final choice |
| --- | --- |
| D1 | Claude Haiku 5.5 behind the `extract()` adapter; Sonnet 5.5 only if the eval harness misses the D24 targets; paid API tiers only |
| D2 | Languages: English, Hinglish, Malayalam-English. Keyboard dictation first; Sarvam Saaras v4 only if food/number word accuracy < 90% |
| D11 | Google Cloud Run, `asia-south1` (Mumbai), scale to zero. Azure Container Apps is the documented fallback |
| D19 | Trainer share link, flex weeks and WhatsApp move out of V1 entirely (revisit only with a public-product ADR) |
| D27 | V1 scope is now **accepted**: P0 = food, workout sets, weight, waist, logical day (default 04:00), the six differentiators (weekly evidence check, household pots, portion calibration, evening protein gap fixer, mixed Hinglish/Malayalam-English log, ranges). P1 = body-fat estimate, opt-in adaptive maintenance, oil bottle ledger, Sunday check-in, sleep/steps, label OCR |
| D28 | Merge order: PR #2 into `docs/product-foundation`, then ChatGPT's alignment commit, then PR #1 into `main` |

Everything else (D3–D10, D12–D18, D20–D26) is accepted exactly as written in the answers file.

## Alternatives considered
Listed per decision in the answers file.

## Consequences and risks
- PR #1 must be aligned (answers file, section 9.2) before merge to `main`.
- Owner actions: make the repo private; buy a kitchen scale; set a $5 hard cap on the AI provider account; start daily logging in week 3.
- Malayalam support in browser dictation is unverified; D2 has a measured fallback.
- Supabase Free has no automatic backups; the nightly backup job (D12) must exist before real data.

## Validation/rollback plan
Each decision is reversible by a new ADR. Revisit D1/D2 after the first eval report, D11 if cold starts hurt daily use, D14 if the 11-table model blocks a feature.
