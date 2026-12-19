# AI workflows — v0.2 (proposed contracts)

Approved product scope: mixed food/workout/weight/waist logging and six differentiators; implementation and model/provider selection remain proposed.

## Pipeline
1. Typed or editable voice transcript; benchmark device dictation vs optional STT. Disclose cloud processing; no durable audio and discard raw transcript after confirmation by default.
2. Extract structured action proposals with strict discriminated schema; no model-generated authoritative nutrients, no direct mutations.
3. Validate each action, resolve aliases, units, dates and consented saved portions/recipes; clarify material uncertainty.
4. Nutrition engine matches permitted source, converts edible/raw/cooked quantities and household share, calculates sourced ranges. Outcome module computes deterministic evidence from confirmed records.
5. Preview separate cards, allow selected subset confirmation in one transaction, stable action IDs and payload hash; retry returns same result, conflicting payload rejected. Draft corrections only; saved edits require explicit selection.
6. Refresh daily/weekly views; save calibrated portions or recipes only with explicit confirmation.

## Multi-action extraction example (synthetic, illustrative JSON contract, not code)
```json
{
  "schema_version": "0.2",
  "actions": [
    {"action_id": "a1", "type": "log_food", "date_expression": "today", "items": [{"name": "dal", "quantity": 1.5, "unit": "katori", "preparation": null, "batch_reference": null}]},
    {"action_id": "a2", "type": "log_workout_sets", "date_expression": "today", "exercise": "bench press", "sets": [{"reps": 8, "load": 35, "unit": "kg", "repeat": 3}]},
    {"action_id": "a3", "type": "log_weight", "date_expression": "today", "value": 74, "unit": "kg"},
    {"action_id": "a4", "type": "log_waist", "date_expression": "today", "value": 82, "unit": "cm", "site": "navel"}
  ],
  "clarifications": []
}
```
Server assigns trusted request/action keys and resolves date expressions using logical day policy. Each variant has required fields, bounded values and explicit unknowns; repeated sets expand only after confirmation. Additional variants proposed: create household batch, calibrate portion, query, draft correction, save/forget preference. Query actions are read-only; no implicit mutations. Sleep/steps P1.

## Nutrition and recommendation workflows
- Approved catalog policy: no IFCT/INDB ingestion until written rights confirmed; USDA after terms review + own calibrated recipes first. Sourced comparable recipes or user label as fallback; estimate stays estimated, unknown if no basis. Distinguish extraction confidence from nutrient uncertainty.
- Pot logging: collect ingredients/oil/yield once, then resolve share by measured grams or calibrated serving. Clarify missing yield; no universal oil grams. Calibration records food-specific grams/volume, source, version and consent; never silently overwrite.
- Weekly evidence check: deterministic trend windows, comparable lifts, weight/waist and protein coverage. Proposed headline states encouraging trend / mixed evidence / insufficient evidence, with evidence and one optional practical action. No claim of muscle loss or fat change as fact.
- Evening protein gap: use confirmed protein range and user-set goal, suggest saved foods with estimated portions/calories/protein, respect preferences and incomplete data; no pressure to eat or automatic target changes.
- P1 body-fat and adaptive maintenance require validation, opt-in, sufficient coverage and explicit confirmation; no universal error bounds or fixed heuristic treated as truth.

## Evaluation before Phase 2
100+ synthetic text utterances with held-out cases; separate consented actor/synthetic audio benchmark for English/Hinglish, accents, code-switching, numerals, units, negation, noise and food names. Score food/quantity/unit/action accuracy, critical errors, abstention, correction burden, task completion, catalog coverage and end-to-end nutrient error against sourced reference recipes. Deterministic mock CI; controlled live eval runs with model/prompt versions and cost. Test prompt injection, malformed inputs, retries, partial confirmation, date boundaries, provider failures, authorization and safety. No owner recordings or personal data in fixtures.
