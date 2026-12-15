# Phased roadmap — v0.2

Owner-approved requirement placement and instruction to complete discovery/evaluation before Phase 2; dates, thresholds and implementation choices proposed. No phase implemented or tested.

## Phase 0 — discovery and decisions
- Resolve personal pilot vs public product, repo visibility, stack, language/device coverage, privacy/retention and budget ADRs.
- Verify USDA dataset rights and regional fit; no IFCT/INDB ingestion until written rights confirmed; propose NIN permission request.
- Dogfood Claude-reported private prototype for 2–4 weeks only after checking storage, external calls and privacy; trial weekly evidence, pots, calibration, protein gap and ranges. Prototype not independently inspected. Keep all real logs private; only synthetic patterns in repo.
- 10–15 interviews with Indian gym-goers who tried tracking; test pain, weekly evidence mockup and pot flow. Consent, no personal health data in repo.
- One-page landing page/waitlist, proposed positioning and price hypothesis; measure signups per 100 visitors, no payments or sensitive health collection. Owner approval before public launch/data collection.
- Record keep/change/kill findings; proposed success thresholds approved by owner.

## Phase 1 — evaluation and thin vertical slice
- Before Phase 2: complete dogfood/interviews/landing page and evaluation harness; these can overlap with approved engineering after privacy/ADR gates.
- 100+ synthetic text cases and held-out audio/text evaluation; benchmark dictation, extraction, catalog/portion accuracy, safety, cost and latency. Version prompts/models; deterministic mock CI and controlled live runs.
- After owner authorizes implementation: typed food → sourced calculation → review → transaction → daily totals; then sets/weight/waist on same action contract. Auth, RLS, export/delete and retry/date tests before real data.
- Exit: discovery findings documented, owner-approved thresholds and ADRs, evaluation results and tested vertical slice; no Phase 2 before all four discovery/eval activities complete.

## Phase 2 — voice-first MVP
- Integrated Today composer, mixed Hinglish logging, review cards, manual fallback, history and logical day.
- Household pot logging, one-time calibration, honest ranges, evening protein gap fixer.
- Weekly evidence check with headline/evidence/coverage/insufficient or mixed state, comparable lift and weight/waist trends.
- Accessibility, security, observability, deletion/export and cost controls; validate voice early rather than waiting for polish.
- Exit: all P0 acceptance criteria and release gates tested; owner approves pilot/beta scope.

## Phase 3 — private beta / P1
Only after licensing/privacy/security gates and owner approval; proposed 8+ weeks private use before wider release, not efficacy proof. Improve accuracy and retention. P1 body-fat estimate, adaptive maintenance, oil ledger, trainer share, flex weeks, Sunday check-in; optional other P1 items after validation.

## Phase 4 — Later
WhatsApp logging only after demand, Business API cost/privacy review; other integrations/native/paid tiers after evidence. No payment build before pricing validation.

## Delivery
Small PRs, selective ADRs, proportional contracts, tests for risky behavior, no parallel unreviewed edits. See PROJECT_STATUS.md.
