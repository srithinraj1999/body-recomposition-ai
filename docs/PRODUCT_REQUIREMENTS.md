# Product requirements — v0.2

**Approved scope:** owner instruction dated 2026-12-15 explicitly selects the P0/P1/Later placement below and catalog policy. Detailed acceptance criteria, thresholds, UX and technical choices remain **proposed**. No feature is implemented or tested.

## P0 — MVP
- Sign in; optional user-set calorie/protein goals, locale, units, timezone and logical day boundary (configurable; proposed default 04:00 local).
- Log food, workout sets, weight and waist by typed or voice input. Exercise, load/unit, reps, set count and optional effort; distinguish bodyweight/unilateral movements. Waist uses consistent site and measurement protocol; weight and waist optional.
- Today screen conversational composer, editable transcript, per-action review, clarification, confirm, edit/undo/delete and manual fallback. Saved entries require explicit selection for correction.
- Daily calories/protein and history; nullable sourced carbs/fat/fibre/sodium where available, no missing=zero. Comparable per-exercise trends, weight trend and waist trend.
- Explicitly saved meals, portions and preferences, editable/deletable; export (CSV bundle/JSON with units, provenance, dates, schema version and formula-injection protection) and account deletion. No durable audio; discard raw transcript after confirmation by default (retention details proposed).

## Six approved MVP differentiators — proposed acceptance criteria
| Feature | Acceptance criteria |
|---|---|
| Weekly evidence check | Plain-language headline plus evidence, coverage and trend windows for waist, weight, comparable lifts and protein logging. Insufficient/mixed state when data sparse/conflicting. One optional practical adjustment; no muscle/fat diagnosis or automatic target change. |
| Household pot logging | Capture ingredients, preparation, oil and cooked yield once; allocate personal share by grams or calibrated serving count. Support leftovers and edits; preserve historical snapshots. Unknown yield/portion produces range or clarification. |
| One-time portion calibration | Confirm measured weight/volume for household units and food-specific density; reuse with explicit consent. Version changes, allow recalibration/deletion; no photo inference required. |
| Evening protein gap fixer | Compare confirmed daily protein range to optional user-set goal; show plausible gap and 1–3 saved-food options with quantities, calories/protein ranges and dietary preferences. No forced eating or advice when goal/data absent; opt-in reminder separate P1. |
| Mixed Hinglish voice log | One utterance may contain food, sets and weight; waist also supported as an action. Show independent review cards, allow partial acceptance, explicit dates, retry without duplication. Benchmark code-switching and quantities before claiming support. |
| Ranges not fake precision | Show sourced lower/upper estimates where justified, unknown otherwise; distinguish extraction confidence and nutrition uncertainty. Calibration narrows ranges only with evidence; daily totals flag incomplete coverage. |

## Date and mutation rules (proposed)
Store UTC event time, IANA timezone, local date, logical date and boundary version. Explicit historical override; changing boundary/timezone does not silently rewrite history. Test midnight, DST, travel and backdated logs. Each action has stable idempotency key; same key/different payload conflicts; accepted subset commits atomically, unaccepted actions remain drafts. Concurrent edits use version checks.

## P1 — after MVP (approved placement for named items)
- Optional experimental body-fat estimate with validated formula, limitations and required inputs; no universal error band.
- Opt-in adaptive maintenance estimate, sufficient data and conservative user-confirmed changes; no automatic target adjustment.
- Oil bottle ledger: household consumption is an allocation estimate, not individual ground truth; account for waste, guests and leftovers.
- Trainer share link: explicit opt-in, scoped read-only report, expiry/revocation, no raw transcript.
- Festival/flex weeks: label and contextualize, do not silently remove data or bias trends; transparent inclusion policy.
- Sunday voice check-in: optional tape/hunger/energy reflection; no clinical interpretation.
- Additional proposed P1: optional sleep/steps, composite strength index after validation, label OCR with confirmation, offline queue with privacy controls, gentle reminders, additional macro display.

## Later
WhatsApp voice-note logging (owner-selected Later; business API, privacy and demand review required). Other proposed Later: native app, wearables, plate photo estimation, integrations. No complex workout planning, medical analysis, therapeutic diets or guaranteed outcomes in MVP.

## Release gates (proposed)
Accessible mobile UX, manual fallback, tenant isolation, deterministic nutrient calculations, correction/idempotency/date tests, export/delete, safe recommendations, no real personal data in fixtures. Measure latency, completion, critical quantity errors, coverage and cost per confirmed log. Thresholds require owner approval.
