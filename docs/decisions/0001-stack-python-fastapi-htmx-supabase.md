# ADR 0001 — Stack: Python (FastAPI + HTMX) with Supabase Postgres
Status: Accepted (owner, 2026-12-15)
Date: 2026-12-15
Decision owners: Owner; recorded by Claude

## Context
Earlier proposals named Next.js + TypeScript. The owner prefers not to use TypeScript. The owner's strengths are SQL and Python/PySpark. The app's hard parts are data and AI work: extraction, catalog matching, portion maths, trends, evaluation sets.

## Decision
- **Language:** Python 3.12+ for all application logic.
- **Web:** FastAPI serving server-rendered HTML (Jinja2 templates) with HTMX for interactivity. Mobile-first, installable as a PWA via a web manifest.
- **JavaScript:** only small, self-contained snippets where the browser requires it (mic/dictation button, charts via a pinned charting library). No JavaScript framework, no TypeScript.
- **Database:** Supabase Postgres, accessed with SQL (SQLAlchemy Core or psycopg), migrations via Alembic, row-level security enabled.
- **Contracts and tests:** Pydantic models for every request, AI extraction schema and domain object; pytest; the evaluation harness in Python.
- **AI:** provider adapters as already proposed (`extract(text, context) -> proposal`); no vendor SDK calls in domain logic.

## Alternatives considered
- Next.js + TypeScript: richest PWA tooling, but a new language for the owner.
- Reflex or Flet (Python-generated UI): app-like without JavaScript, but younger frameworks with fewer examples.
- Flutter/Dart: native apps, but a new language and still needs a backend.

## Consequences and risks
- Offline capture is weaker than a JavaScript single-page app; acceptable for v1 (offline queue is P1).
- UI interactions are simpler; the review card, edits and charts must be designed for HTMX partial updates.
- Hosting choice (a low-cost Python host) remains open and needs a small ADR.
- Supabase auth with one user, or a simpler single-user login, to be chosen in the first vertical slice.

## Validation/rollback plan
The first vertical slice (typed log -> parse -> review card -> commit -> daily totals) must feel fast on the owner's phone. If HTMX cannot deliver the review-card UX acceptably, revisit with Reflex or a small JavaScript island before Phase 2.
