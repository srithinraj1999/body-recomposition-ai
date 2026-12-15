# Shared engineering instructions (human + ChatGPT + Claude)

This repository is the shared source of truth. **Read this file, docs/PROJECT_STATUS.md, docs/PRODUCT_REQUIREMENTS.md, docs/SYSTEM_ARCHITECTURE.md and decisions/** before changes.

## Rules of engagement
- Work on dedicated branches; submit a PR with scope, assumptions, testing and documentation changes. Do not overwrite another agent's in-progress work.
- Treat architecture and stack decisions as **proposals** until the owner approves an ADR. Record trade-offs and reversible decisions; do not silently change settled decisions.
- Use the task's GitHub issue/PR for handoffs. Update docs/PROJECT_STATUS.md only after changes are actually merged or clearly identify branch-only status.
- Follow the contract-first flow: user story -> acceptance criteria -> schema/API contracts -> implementation -> tests -> docs.
- Favor small independently testable modules. Use typed request/response contracts, explicit schema migrations and clear error handling.
- Never commit credentials, tokens, private keys, production data, real voice recordings, personal health records or sample data copied from a user.
- Privacy by default: data minimization, opt-in memory, explicit deletion/export and scoped access. Treat nutrition data as sensitive.
- The AI must **not** be the source of nutritional truth: model extracts claims; validated catalog/rules compute totals. Show assumptions and uncertainty.
- AI mutations must be idempotent, inspectable and reversible. Record source attribution for nutritional values and require review of low-confidence parsing.
- Automated tests for parsing, serving conversions, date/timezones, duplicate events, authorization and delete/export flows are mandatory before release.
- Do not claim a feature works without running the corresponding checks; document unavailable checks and blockers.
- Avoid expensive managed infrastructure for early-stage MVP without measured justification.
- UI: voice-first but never voice-only; keyboard, screen readers, language clarity and accessible contrast must be addressed.

## Definition of done (per feature)
Documented acceptance criteria; passing tests; observability and failure behavior; authorization/privacy review; documented limitations; user-readable UX copy; updated status/ADR where relevant.

## Collaboration handoff format
Include: **Objective, Current branch/PR, Files changed, Decisions needed, Tests run, Risks/blockers, Next task.**

## Important
This is not a medical device. Nutrition guidance is informational and must not substitute clinician advice, especially for medically complex users.
