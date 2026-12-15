# Logical database schema — v0.2 (proposed design, no DDL)

Owner-approved scope and catalog policy drive this design; table names, types and retention remain proposed. PostgreSQL UUIDs, timestamptz, owner-scoped rows, migrations and constraints.

| Table | Important fields / purpose |
|---|---|
| profiles | user_id PK, timezone IANA, locale, units, day_start_hour, boundary_version, consent_version |
| goals | id, user_id, optional kcal/protein targets, effective dates |
| meals | id, user_id, eaten_at UTC, timezone, local_date, logical_date, boundary_version, source_type, status, version |
| meal_items | id, user_id, meal_id, food_id?, recipe_batch_id?, calibration_id?, amount, unit, grams_low/high?, preparation, confidence, assumptions, version |
| nutrient_snapshots | id, user_id, meal_item_id, kcal_low/high?, protein_low/high?, nullable carbs/fat/fibre/sodium with units, source/version, basis, estimated, calculation_version, coverage |
| food_catalog | id, display_name, locale, per_100g nutrients nullable, raw/cooked basis, edible basis, source_id/version, rights_status, quality_tier |
| food_aliases | id, food_id, alias, language |
| recipes | id, user_id, name, version, source, default_yield?, saved status |
| recipe_ingredients | id, user_id, recipe_id, food_id, grams_low/high, preparation, edible basis, oil_added/consumed assumptions |
| household_recipe_batches | id, user_id, recipe_id/version, cooked_at, cooked_yield_g?, serving_count?, calibrated_unit?, oil_consumed_range?, yield_basis, snapshot_version |
| household_batch_ingredients | id, user_id, batch_id, food_id, actual quantity/range, preparation, source/version; immutable batch inputs |
| portion_calibrations | id, user_id, food_id or alias, unit, grams_low/high, volume_ml?, density_basis?, method, version, confirmed_at, consent_scope, active |
| saved_meals | id, user_id, name, version, confirmed_at; references versioned saved meal items |
| saved_meal_items | id, user_id, saved_meal_id, food/recipe reference, amount, unit, calibration version |
| user_memories | id, user_id, category, key, value_json, consent_scope, last_confirmed_at; explicit preferences only |
| exercises | id, canonical_name, movement_variant, load_basis |
| exercise_aliases | id, exercise_id, alias, language |
| workout_sets | id, user_id, exercise_id, session_id?, set_no, reps, load_kg?, load_basis, side?, rpe?, performed_at, timezone, local_date, logical_date, boundary_version, version |
| weight_checkins | id, user_id, measured_at, weight_kg, timezone, local_date, logical_date, boundary_version, version |
| body_measurements | id, user_id, measured_at, waist_cm?, waist_site, protocol, timezone, local_date, logical_date, boundary_version, version; additional sites P1 |
| processing_requests | id, user_id, request_key, payload_hash, status, model_version, expires_at; no durable raw transcript |
| action_commits | id, user_id, request_id, action_key, payload_hash, entity_type/id, result_version; unique(user_id, action_key) |
| audit_events | id, user_id, entity_type/id, event_type, occurred_at, minimal metadata; append-only within retention policy |

P1 proposed tables only after scope review: daily_metrics (sleep/steps), oil_ledger, share_tokens (hashed, expiry/revocation), flex_week_annotations, checkins, adaptive_estimates. No public sharing in P0.

## Calculation and integrity
- Catalog: **approved** no IFCT/INDB ingestion until rights confirmed; USDA terms verified before use + own calibrated recipes. Store source/license/version and provenance; user confirmation never upgrades an estimate to verified.
- Household batch nutrients = sum of sourced edible ingredient quantities adjusted for preparation/consumed oil; allocate by personal share / cooked yield or calibrated serving count. Avoid double counting oil, handle leftovers and heterogeneous portions; flag uncertain allocation. Unknown is not zero. Historical snapshots remain stable when recipe/calibration changes.
- All user-owned children enforce matching owner FK/RLS; no cross-user references. Positive quantities, nonnegative nutrients, ordered ranges, nullable unknowns. Index user/logical_date and exercise/time.
- Commit selected actions atomically; unique keys, payload hash conflict, optimistic version checks. Edits recompute snapshots transactionally; delete/export include derived data and memory, documented backup retention.
- UTC + IANA timezone + local/logical date + boundary version stored on dated records; explicit override, no silent rebucketing. Proposed 04:00 default pending owner choice.
- Daily totals and weekly evidence derived from committed rows; sum known ranges and flag incomplete coverage. No independent editable summary totals. Outcome rules/version and evidence windows must be reproducible.
- No raw audio or raw transcript durable storage by default; ephemeral draft TTL and minimal audit. Retention, RLS policy tests, rounding and formula versions remain open.
