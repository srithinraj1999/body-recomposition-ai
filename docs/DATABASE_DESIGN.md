# Logical database schema — proposed v0.1

Use PostgreSQL; UUID primary keys, created_at/updated_at timestamptz, owner-scoped row permissions and migrations. This is a **design specification**, not applied DDL.

| Table | Important fields | Notes |
|---|---|---|
| profiles | user_id PK/FK, timezone, units, locale, consent_version | Minimize sensitive data |
| goals | id, user_id, daily_energy_target_kcal?, daily_protein_target_g?, effective_from, effective_to? | User-editable; optional |
| meals | id, user_id, eaten_at, local_date, source_type, transcript_redacted?, status, idempotency_key | No raw audio default; unique(user_id,idempotency_key) |
| meal_items | id, meal_id, food_id?, display_name, amount, unit, grams_estimate?, preparation?, confidence, assumptions_json | Item-level correction |
| nutrient_snapshots | id, meal_item_id, kcal?, protein_g?, source_id, source_version, estimated, calculation_version | Snapshot so historical totals are stable |
| food_catalog | id, display_name, locale, standard_unit, kcal_per_100g?, protein_g_per_100g?, source_id, source_version, status | Validated/labeled values |
| food_aliases | id, food_id, alias, language | Localized search |
| recipes | id, owner_id?, name, yield_grams?, version, source | Saved recipe; private when owner_id set |
| recipe_ingredients | id, recipe_id, food_id, quantity_grams | Recipe-based estimates |
| user_memories | id, user_id, category, key, value_json, consent_scope, last_confirmed_at | Opt-in/edit/delete; no raw chat dump |
| weight_checkins | id, user_id, measured_at, weight_kg | Optional and distinct from food logs |
| processing_requests | id, user_id, idempotency_key, kind, status, model_version, created_at | Retry/result state; avoid raw audio |
| audit_events | id, user_id, entity_type, entity_id, event_type, occurred_at | Minimal metadata; defined retention |

## Data integrity
- All user-owned resources must validate user identity; foreign keys cascade or use documented deletion strategy.
- Ensure numeric quantities > 0; nutrient values nonnegative where defined.
- Retain provenance and confidence for estimates; unknown is different from zero.
- Prevent cross-user object access; index (user_id, local_date) on meals.
- Editing a meal should replace/recalculate dependent snapshots transactionally.
- Consider recipe versioning, multilingual units, cooking yield and raw-vs-cooked reference basis.
- Implement separate temporary transcription handling with short retention TTL, not durable user audio storage.

## Daily totals
Use a query/view summing committed meal item snapshots by each meal's local_date. Avoid storing independent user-controlled summary totals without reconciliation.

## Remaining design decisions
Deletion retention and backups; auth provider; RLS policy test strategy; catalog source/license; whether to persist parsed transcript; recipe modeling and rounding policy; migrations and analytics consent.
