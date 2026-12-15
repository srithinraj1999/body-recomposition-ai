# System architecture — v0.2

**Status:** owner-approved feature scope and catalog restriction; all stack, service contracts and implementation details below proposed, not implemented/tested.

```mermaid
flowchart LR
  UI[Today composer and review] --> API[Authenticated API]
  Dict[Device dictation or optional STT adapter] --> UI
  API --> Extract[Structured multi-action extraction]
  API --> Nutri[Nutrition and recipe engine]
  API --> Outcome[Deterministic outcome module]
  API --> DB[(PostgreSQL)]
  Nutri --> DB
  Outcome --> DB
  API --> UI
```

## Proposed stack and boundaries
Next.js/TypeScript mobile-first PWA, server routes, Supabase PostgreSQL/auth/RLS candidate; one deployable service, pure domain modules, no separate FastAPI unless justified. Validate hosting, auth, transactional RPC and device UX before ADR approval. Provider adapters isolate STT and LLM; keyboard/browser dictation first candidate, not guaranteed on-device. Prominent voice affordance plus typed/manual fallback. Server STT only after benchmark and owner approval of privacy/budget.

## Request flow
1. Capture typed text or editable dictation; disclose actual device/vendor data flow. No durable audio; temporary processing only if necessary. Discard raw transcript after confirmation by default.
2. Authenticated interpretation request with locale, timezone, event time, request ID and minimal consented context. LLM emits discriminated action array, not nutrients or DB writes.
3. Validate types, dates, units, quantities and references; resolve food/recipe/portion and exercise aliases. Ask targeted questions for material ambiguity.
4. Nutrition engine calculates sourced snapshots/ranges; outcome module reads committed weight/waist/sets/protein. Preview separate action cards.
5. Confirm selected actions in one transaction; stable per-action IDs and payload hashes prevent duplicate writes; reject conflicting retries, use version checks for edits. Unselected actions remain drafts with expiry.
6. Refresh daily/weekly derived views after commits, corrections or deletion; minimal audit metadata. Save portions/recipes/preferences only with explicit confirmation.
7. Outcome module produces plain headline + evidence + coverage + insufficient/mixed state; comparable per-lift trends, weight/waist trends, protein days. No inferred muscle loss. Protein gap fixer uses confirmed totals/ranges, user-set goal and saved foods; bounded optional suggestions. P1 body-fat/adaptive maintenance behind opt-in and validation.

## Catalog policy (approved)
No IFCT/INDB ingestion until rights confirmed in writing, including private pilot. Start with USDA FoodData Central datasets after verifying terms and regional suitability, plus own calibrated recipes with permitted ingredient sources. Seek NIN permission in parallel (proposed task). Match raw/cooked, edible weight, recipe yield, oil consumed, serving density and brands. Fallback sourced comparable recipe or user-entered label; estimated stays estimated even after confirmation. Unknown if no credible basis; no fabricated totals. See DATABASE_DESIGN.md.

## Reliability and privacy (proposed)
Server-side keys, scoped RLS including child tables, no service-role bypass for user requests, rate limits and spend caps, bounded retries/timeouts, no raw health text in telemetry. Treat user input as untrusted data. Store UTC/IANA/local/logical date and boundary version. Separate mutable request state and append-only audit semantics; backup/restore, deletion/export and retention tests before real data. Verify processor terms, regional processing and legal obligations before sharing. See SECURITY_PRIVACY.md for baseline; this revision proposes stricter transcript/audio minimization.
