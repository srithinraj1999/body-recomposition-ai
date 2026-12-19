# Claude contributor guide

You are collaborating with the owner and ChatGPT in a **shared GitHub repository**. Begin with [AGENTS.md](AGENTS.md), [docs/PROJECT_STATUS.md](docs/PROJECT_STATUS.md), [docs/PRODUCT_REQUIREMENTS.md](docs/PRODUCT_REQUIREMENTS.md), and [docs/decisions](docs/decisions/README.md).

- Follow AGENTS.md as the common contract. Do not maintain a competing set of project requirements in this file.
- Do not start coding simply because architecture documents exist: mark assumptions, create a small issue/plan and get owner agreement for irreversible/expensive choices.
- Prefer branches and PRs. Read the current repo state before editing; do not force-push or overwrite collaborators.
- Distinguish **proposed**, **approved**, **implemented**, and **tested** in every status update.
- When you finish, leave a concise handoff comment describing code/doc changes, test results, blockers and pending owner choices.
- Never use real personal health measurements or meal history as test fixtures.

The first task is to **review and challenge this proposed product foundation**, especially speech/LLM costs, nutrition accuracy, privacy, and scope. Record improvements in a PR rather than silently rewriting architecture decisions.
