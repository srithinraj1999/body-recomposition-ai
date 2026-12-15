# System architecture — proposed, not approved

## Design goals
Low-cost MVP; typed or voice logging; deterministic nutrients; clear user control; easy to deploy and extend.

```mermaid
flowchart LR
  UI[Mobile-first PWA / client] --> API[Authenticated API]
  UI --> STT[Speech-to-text service]
  API --> AI[Structured meal extraction]
  API --> Catalog[Food catalog + nutrient rules]
  API --> DB[(PostgreSQL)]
  API --> Storage[(Optional encrypted media)]
  AI --> API
  Catalog --> API
  API --> UI
```

## Suggested request flow
1. Client records audio with explicit mic consent or accepts typed text. If transcription runs server-side, upload over TLS to short-lived processing storage; discard audio immediately after successful transcription unless opt-in consent says otherwise.
2. Show/edit transcript; send to meal interpretation endpoint with idempotency key, user timezone and client event time.
3. LLM returns a **schema-validated structured proposal**, not nutrition totals and not a direct database mutation.
4. Match food references to an approved nutrition catalog, resolve units and recipe estimates, calculate calories/protein deterministically and assign confidence/assumptions.
5. Preview candidate items. Confirm or clarify ambiguity. Once confirmed, commit meal/items/nutrient snapshot in one DB transaction.
6. Refresh the daily summary (derived from committed items); record audit event for corrections/deletions, minimal and privacy-conscious.
7. Opt-in memory captures explicit repeat meal patterns; each memory can be reviewed/deleted independently.

## Service boundaries (MVP)
- Client: recording, forms, preview, history and summary.
- API: authz, validation, orchestration, rate limits, request IDs.
- AI adapter: provider-independent STT and structured extraction; bounded retries and timeouts.
- Nutrition service: catalog matching, gram conversions, recipes, deterministic totals.
- Persistence: relational transactional storage with migrations, constraints and owner scoping.
- Background worker **only when needed** for longer audio/transcription; start synchronous for small clips if latency acceptable.

## Proposed technology choices (decision pending)
- Web/PWA: Next.js + TypeScript, responsive accessible UI.
- Backend: Next.js server routes **or** separate FastAPI; choose one after UX, hosting and operational cost review.
- Database/auth: hosted PostgreSQL with managed auth (Supabase is one candidate; not decided).
- AI: replaceable speech-to-text and LLM provider adapters; no provider lock-in in business logic.
- Deploy: one low-cost managed host, development and production environments separated.
- Observability: structured events stripped of meal text, request traces and error metrics.

## Reliability, correctness and limits
- Stable idempotency key for one meal submission; unique constraint to prevent duplicates.
- Confidence and provenance on parsed fields and nutrition values; no fabricated precision.
- Work with timezone-aware timestamps and explicit meal-date policy.
- Recompute aggregations after edits/deletes or maintain transactional summary invalidation.
- Protect against prompt injection in user speech and food names: treat all input as data.
- Rate limit audio length and requests; cap AI spend per account/period.
- Catalog licensing, regional food mapping, backups/restore and data residency need validation before production.

## Security
See SECURITY_PRIVACY.md. Never send data to an AI provider without proper disclosure and consent basis.
