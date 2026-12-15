# Claude architecture review of PR #1 — 2026-12-15

**Reviewer:** Claude · **Reviewed:** PR #1 `docs/product-foundation` (commit `7b6922a`), all of `AGENTS.md`, `CLAUDE.md`, `README.md`, `.gitignore`, `docs/**`
**Status of everything below:** **proposed**. Nothing here is approved, implemented or tested.

## Summary

The foundation is careful and safe, with good engineering rules: deterministic nutrition, idempotent writes, provenance, privacy by default, provider adapters. It has one structural problem and four smaller ones.

1. **The documents describe a voice calorie and protein logger, not a body recomposition app.** Recomposition is judged by outcomes: waist down, strength up, weight roughly stable. The proposal has no workout logging, no strength trend, no tape measurements, no body-fat estimate and no "is it working?" verdict. `weight_checkins` is the only outcome data. Without these, the product name and the USP do not match the product.
2. **Voice-first Indian food logging is not a differentiator on its own.** HealthifyMe, the main Indian competitor, already advertises voice and text logging through its AI assistant Ria, plate photo logging ("Snap"), automatic logging from gallery photos, and barcode scanning ([healthifyme.com/alpha](https://www.healthifyme.com/alpha/), [TechCrunch, 2023](https://techcrunch.com/2023/09/21/khosla-backed-healthifyme-introduces-ai-powered-image-recognition-for-indian-food/)). The differentiation hypothesis in `PRODUCT_VISION.md` needs a sharper core (see USP below).
3. **The nutrition data plan has a licensing blocker.** The IFCT 2017 PDF says it may be reproduced for personal use with acknowledgment, but no part may be stored in a retrieval system without permission ([NIN, IFCT 2017](https://www.nin.res.in/ebooks/IFCT2017.pdf)). INDB (1,014 cooked Indian recipes, per 100 g and per serving) calls itself open access, but it is built on IFCT values, its repo says the IFCT files must be requested from NIN, and no licence file is shown ([INDB portal](https://www.anuvaad.org.in/indian-nutrient-databank/), [INDB repo](https://github.com/lindsayjaacks/Indian-Nutrient-Databank-INDB-)). This must be settled before any public release.
4. **Scope is undecided between a personal tool and a public product.** That single choice changes auth, privacy law, consent UX, pricing, catalog licensing and how much process is needed. It should be ADR 0000.
5. **The process is heavy for one owner and two AI assistants.** Contract-first plus an ADR per choice plus a full definition of done before any vertical slice risks months of documents and no usable app.

## Decision 0 (owner): personal tool or public product

| | Personal tool first | Public product first |
| --- | --- | --- |
| Users | Owner only (plus a few friends later) | Anyone |
| Catalog licensing | Personal use of IFCT is permitted with acknowledgment | Needs written permission or a different source |
| Privacy law | Minimal | India's DPDP Act and app-store health-data rules apply; consent records, deletion, processor agreements |
| Auth | Single account | Full auth, tenant isolation tests |
| Time to daily use | Weeks | Months |

**Recommendation:** build as a personal tool with **production-quality engineering** (typed contracts, tests, migrations, owner-scoped rows) so it can become multi-user later without a rewrite. Release to others only after 8+ weeks of the owner's own daily use proves the loop works. Keep the multi-user design choices that are cheap now (user_id on every row, RLS, export/delete) and defer the expensive ones (consent versioning, DPDP processes, pricing).

## Missing requirements

### P0 additions: the recomposition outcome loop

| # | User story | Why it is P0 |
| --- | --- | --- |
| R1 | I can log workout sets by voice or text ("bench 3 sets of 10 at 40 kg") in the same input as meals | Strength is half of recomposition; a second app breaks the loop |
| R2 | I can log weekly tape measurements (neck, waist at navel, lower belly, hips, thighs, arms, chest) | Waist is the most reliable at-home fat signal during a recomp, where scale weight barely moves |
| R3 | I see an estimated body-fat % from tape measurements (US Navy method) as a trend, with its error stated | Gives the user a goal they can track ("25% to 18%") |
| R4 | I see a strength index: % change in best estimated one-rep max across my main lifts vs my first 2 weeks | Detects muscle loss during a deficit |
| R5 | I see a weekly recomp verdict combining waist, strength and 7-day-average weight trends, in plain words ("Recomp working", "Losing muscle: eat a little more", "Stalled") | This is the product's answer to "is it working?" |
| R6 | My calorie target adapts to my measured maintenance after 3+ weeks (intake vs 7-day weight trend, 7,700 kcal/kg, clamped to ±25% of formula) | Formula maintenance estimates are often off by hundreds of kcal; adaptive targets are what serious users pay for |
| R7 | One utterance can contain several intents: food, sets, weight, sleep, steps ("weight 78.4, slept 6 hours, lunch 2 roti dal") | Real speech mixes them; one review card is faster than four forms |
| R8 | A logical day boundary (default 4 am local) so a 1 am dinner counts toward the previous day | `PRODUCT_REQUIREMENTS.md` asks for "explicit date rules" but none are proposed |

### P1 additions

- **Carbs, fat, fibre and sodium** with calories and protein. Sodium explains overnight weight jumps (water), which otherwise cause users to quit. Full micronutrients can wait for catalog coverage.
- **Cooking oil and ghee model.** In Indian home cooking, added fat is the largest single error source in a curry estimate. Ask one question ("light / normal / heavy oil") or let saved recipes carry measured oil.
- **Learned personal portions** ("my roti is 45 g, my katori is 180 ml") updated from corrections. This is cheaper and more accurate than any model.
- **Nutrition-label photo** for packaged foods: reading printed values is near-exact and cheap. Plate-photo estimation can stay out of scope.
- **Offline capture queue:** log while offline, sync later with the idempotency key already designed.
- **Gentle reminders** (weigh-in, weekly tape, evening protein check), opt-in only.
- **Data export as CSV** in a documented schema (the owner works in SQL; this is also the "data portability" requirement).

## USP: what this app is that HealthifyMe is not

Proposed positioning: **"Tell it what you ate and lifted. Every Sunday it tells you, honestly, whether your recomp is working, and what to change."**

1. **Outcome verdict, not just a food diary.** Food apps report inputs. This app connects inputs (food, protein, training, sleep) to outcomes (waist, strength, body-fat trend) and states a weekly verdict.
2. **Adaptive targets from the user's own data** (R6), surfaced with the reasoning shown.
3. **Personal portion memory** for Indian home food: the app learns this household's roti, katori and oil level.
4. **One mixed voice log** for meals, sets and body readings (R7).
5. **Honest uncertainty**, already in the proposal and worth keeping: estimates are labelled, sources are shown.

## Technical risks

| Risk | Where | Impact | Mitigation |
| --- | --- | --- | --- |
| Catalog coverage: IFCT is ~528 raw foods; users say cooked dishes ("rajma chawal", "paneer bhurji") | AI_WORKFLOWS step 4 | Most voice logs fail to match, so the "AI is never the source of truth" rule blocks logging | Recipe layer from the start (INDB-style ingredients × yield); a labelled **Estimated** tier for unmatched items, user-confirmed, promoted to a personal catalog entry after confirmation. State this fallback policy explicitly |
| Catalog licensing (IFCT, INDB) | DATABASE_DESIGN `food_catalog` | Cannot ship publicly | Decision 0; for public release, request NIN permission or build from USDA FoodData Central (US public domain) plus own recipe compositions; Open Food Facts for packaged goods carries ODbL share-alike terms, needs legal review |
| Hinglish and food-word speech recognition | AI_WORKFLOWS step 1 | Wrong words ("rajma" heard as "Rama") silently become wrong foods | Benchmark STT on a synthetic Hinglish food set before choosing; pass a food vocabulary hint where the provider supports it; always show the editable transcript |
| LLM extraction quality on Indian portions | AI_WORKFLOWS step 2 | Over/under counting | Golden test set (100+ synthetic utterances with expected JSON) run in CI against the chosen model; track field accuracy per release |
| Multi-turn voice corrections ("make that 2 eggs") | Conversation intents | Hard reference resolution, easy to edit the wrong meal | MVP: corrections only on the open draft card, or tap-to-edit; voice correction of saved meals in a later phase |
| Body-fat estimate misread as precise | R3 | Users chase noise | Show as trend only, with "± 3–4 points" text; never a single big number without the trend |
| Cost model understates tokens | COST_ESTIMATION | Small | 1,000 input tokens is low once catalog candidates and saved portions are in the prompt (2–4k is likelier); still well under 1 US cent a log, so cost is not the main risk, accuracy is |
| Repo is public | PR #1 notes | Health data, keys or personal measurements leak | Make the repo private now, or keep it public and add secret scanning plus a pre-commit hook; never commit personal logs |

## Simplifications

1. **Drop server-side speech-to-text for the MVP.** Use the phone keyboard's dictation (Gboard handles Hinglish) or the browser's speech API into an editable text box. That removes audio upload, audio retention policy, the STT vendor, its cost and the "malicious audio" threat class. Add a server STT adapter only if dictation measurably fails the benchmark.
2. **Drop the separate Chat screen** in the MVP. One input box, one review card, intents routed from the parse result. Questions ("how much protein today?") can be answered from the dashboard.
3. **Replace consent-scoped memory tables with two simple things:** saved meals and learned portions, both visible and deletable on one screen. `user_memories` with `consent_scope` is premature for a personal tool.
4. **Collapse `processing_requests` and `audit_events`** into one `events` table for the MVP (idempotency key, kind, status, entity id).
5. **One stack, decided now.** Recommendation: Next.js (TypeScript) PWA with server routes for AI calls, plus Supabase (Postgres, auth, row-level security), on a free or low-cost tier. It avoids a second service and a second language. A Python FastAPI service is the alternative if the owner prefers Python for the nutrition engine; do not run both.
6. **ADRs only for choices that are costly to reverse** (stack, catalog source, data retention). Everything else goes in the PR description.

## Development strategy

1. **Dogfood before building.** A working single-file prototype already exists (built in Claude, private to the owner) covering voice/text logging, workouts, tape measurements, body-fat estimate, adaptive targets and the weekly recomp check. The owner should use it daily for 2–4 weeks and keep notes on every correction. That produces the real requirements and the shape of the synthetic test set. **Do not commit personal logs to this repo**; write synthetic examples that mirror the patterns.
2. **Evaluation harness first** (Phase 1, week 1): `eval/utterances.jsonl` with 100+ synthetic utterances (English, Hinglish, mixed intents, corrections, workouts) and expected structured output; a script that scores any model adapter. Choose the model with this, not by brand.
3. **Thin vertical slice** (as proposed, extended): typed text → parse (food **and** sets **and** weight) → catalog/recipe match → review card → transaction → daily totals and today's sets.
4. **Outcome slice:** measurements, body-fat trend, strength index, adaptive TDEE, weekly verdict. This is the USP and should ship before polish.
5. **Voice and polish:** dictation UX, offline queue, reminders, export.
6. **Private beta** only after Decision 0 and the catalog licence are settled.

## Notes on individual files

- `AGENTS.md`: strong. Add: "Owner's personal measurements and logs never enter the repo, including as 'anonymised' fixtures." Change "contract-first" to apply to cross-module contracts, not every UI change.
- `CLAUDE.md`: fine as is.
- `README.md`: "Not MVP: complex workout planning" is right, but **workout logging** must not be excluded with it. Clarify.
- `PRODUCT_VISION.md`: replace the differentiation list with the USP section above; add the competitor check.
- `PRODUCT_REQUIREMENTS.md`: add R1–R8; P0 story 7 should name the macros shown.
- `SYSTEM_ARCHITECTURE.md`: remove STT from the MVP diagram (dictation instead); add a Recomp engine box (targets, body fat, strength index, verdict) beside the Nutrition service.
- `DATABASE_DESIGN.md`: add `workout_sets` (user_id, local_date, exercise_id, set_no, reps, weight_kg, rpe?), `exercises` (with aliases), `body_measurements` (one row per session with site columns in cm), `daily_metrics` (sleep_h, steps, water_l), `user_portions` (user_id, food_id or alias, unit, grams). Add carbs, fat, fibre and sodium to `nutrient_snapshots` and `food_catalog`. Add `logical_date` rule (day-start hour in `profiles`).
- `AI_WORKFLOWS.md`: extend the extraction schema with `sets[]`, `weight_kg`, `sleep_h`, `steps`; define the **Estimated** fallback tier and its promotion rule.
- `COST_ESTIMATION.md`: raise the token assumption to 3k input; note that with keyboard dictation, STT cost is zero for the MVP.
- `SECURITY_PRIVACY.md`: good baseline; add LLM key server-side only, per-user daily AI call cap, and the DPDP note under Decision 0.
- `DEVELOPMENT_ROADMAP.md`: insert the dogfood and eval steps; move the outcome slice ahead of beta.
- `.gitignore`: add `*.pem`, `*.key`, `supabase/.temp/`, `*.csv` under a `data/private/` folder, and `eval/private/`.
- `PROJECT_STATUS.md`: update "Claude: not yet invited" to reflect this review.

## Proposed ADR shortlist with Claude's recommendation

| ADR | Recommendation | Reversible? |
| --- | --- | --- |
| 0000 Personal tool vs public product | Personal first, multi-user-ready schema | Yes |
| 0001 Platform | PWA (installable, works on Android and iOS, one codebase) | Yes |
| 0002 Stack | Next.js + TypeScript + Supabase | Costly |
| 0003 Nutrition catalog | Personal phase: IFCT/INDB with acknowledgment + USDA; public phase: licence or replace | Costly |
| 0004 Voice | Keyboard/browser dictation for MVP; server STT adapter behind a flag later | Yes |
| 0005 LLM | Choose by eval-set score and cost; adapter interface as already proposed | Yes |
| 0006 Data retention | No audio ever stored; transcripts kept with the meal for correction history; export/delete from day one | Costly |

## Handoff

- **Objective:** challenge the PR #1 foundation before any code.
- **Current branch/PR:** `docs/claude-architecture-review` → base `docs/product-foundation`.
- **Files changed:** this file only. No edits to ChatGPT's documents, per AGENTS.md.
- **Decisions needed (owner):** Decision 0; stack; catalog source; repo visibility.
- **Tests run:** none (documentation only). External facts checked on 2026-12-15 against the linked pages.
- **Risks/blockers:** catalog licensing for any public release.
- **Next task:** after owner decisions, ChatGPT or Claude updates the requirement, architecture and database docs with the accepted items in one PR; then start the eval harness.
