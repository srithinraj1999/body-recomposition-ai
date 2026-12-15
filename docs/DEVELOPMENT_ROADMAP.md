# Phased roadmap — draft

Progress is tracked in [PROJECT_STATUS.md](PROJECT_STATUS.md). These are **milestones, not committed dates**.

## Phase 0 — discovery and decisions
- Define target user, release geography/language, platform and non-goals.
- Research comparable logging UX, user interviews and realistic voice behavior.
- Choose food dataset and validate licensing/serving units.
- Evaluate provider costs, retention, data residency and stack options.
- Approve ADRs before implementation.

**Exit:** approved P0 acceptance criteria, ADRs, testable success metrics.

## Phase 1 — thin vertical slice
- Repo standards, CI, lint/test and local instructions.
- Login, single typed meal -> structured parse -> validated lookup -> confirmation -> DB commit -> daily total.
- At least 15 synthetic test cases and idempotency/authorization tests.

**Exit:** end-to-end typed logging works in staging.

## Phase 2 — voice-first MVP
- Browser/mobile mic capture and editable transcription.
- Clarifications, edit/undo, repeat meal opt-in memory.
- History/dashboard, basic progress visualization.
- Secure data export/delete; error/latency/cost monitoring.

**Exit:** usability trial with consented testers, documented failure modes.

## Phase 3 — private beta
- Improve regional food accuracy, recipe/portion estimation.
- Accessibility, reliability, privacy assessment and backup drills.
- Test retention and willingness to return; optimize speech/LLM spend.

**Exit:** measured quality and security requirements meet owner-approved thresholds.

## Phase 4 — expand cautiously
Explore mobile-native app, multilingual experience, optional progress insights, integrations and paid tiers only after beta evidence.

## Delivery rules
Small PRs; one functional vertical slice at a time; no simultaneous unreviewed edits by multiple agents; decision log updated whenever product constraints shift.
