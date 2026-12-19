# Body Recomposition AI

**Status:** Discovery and architecture (no production implementation yet).

A voice-first, habit-centered nutrition companion for people who want to **build or preserve muscle while reducing fat**. The product should make meal tracking feel like a conversation rather than data entry.

## Product principles
1. **Speak naturally:** "I ate three eggs, two chapatis and a cup of tea" becomes a reviewable food log.
2. **Trust over false precision:** show estimates, uncertainty, serving assumptions and an easy way to correct them.
3. **Remember with consent:** retain explicit preferences, goals and reusable meals, not unfiltered private conversations.
4. **Build habits, not guilt:** clear daily progress, supportive prompts, no shame or punitive streak mechanics.
5. **Accessible first:** intuitive flows, simple language, mobile-first controls and editable logs.
6. **Safe nutrition:** educational guidance, not diagnosis or treatment; do not prescribe extreme deficits.

## Proposed MVP
- Chat and push-to-talk input; editable text transcription.
- AI extraction of meal entries, portions, timestamps and preparation.
- Calorie and protein estimates using a curated food catalog and labeled sources.
- Confirmation when quantity or food identity is ambiguous.
- Daily calorie/protein dashboard, log history and progress trends.
- User-controlled goals, preferences, data export and delete.

**Not MVP:** camera-based estimation, wearables, real-time coaching, complex workout planning or autonomous medical advice.

## Start here
- [Product vision](docs/PRODUCT_VISION.md)
- [Product requirements and acceptance criteria](docs/PRODUCT_REQUIREMENTS.md)
- [System architecture](docs/SYSTEM_ARCHITECTURE.md)
- [Database model](docs/DATABASE_DESIGN.md)
- [AI processing and guardrails](docs/AI_WORKFLOWS.md)
- [UX flows and habit design](docs/UX_DESIGN.md)
- [Security and privacy](docs/SECURITY_PRIVACY.md)
- [Cost estimates](docs/COST_ESTIMATION.md)
- [Development roadmap](docs/DEVELOPMENT_ROADMAP.md)
- [Current project status](docs/PROJECT_STATUS.md)
- [Architecture decision log](docs/decisions/README.md)

## Working with Claude and ChatGPT
Read [AGENTS.md](AGENTS.md) first, followed by [CLAUDE.md](CLAUDE.md) when using Claude. Both assistants follow the **same** requirements and architectural decision records. Changes must be proposed via feature branches and reviewed pull requests. Neither assistant should silently treat proposals as approved.

## State of the repository
This branch is a **documentation foundation**, not a running app. Technology choices and costs are provisional until an explicit architecture review. Keep all real user nutrition and medical information out of sample data and Git history.

## License
No license selected. All rights reserved unless the owner decides otherwise.
