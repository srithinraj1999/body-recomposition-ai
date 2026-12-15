# Lead architect answers to the owner's outstanding questions — 2026-12-15

**Author:** Claude (lead architect role, as asked by the owner)
**Inputs read:** AGENTS.md, CLAUDE.md, PR #1 at `fa384fa` (all docs), PR #2 at `b10dc20` (reviews, ADR 0000, ADR 0001), all PR comments up to 2026-12-15 18:03 UTC.
**Status update (2026-12-15, later):** the owner delegated these decisions to Claude; all of D1–D28 are now **accepted** in [ADR 0002](../decisions/0002-v1-architecture-decisions.md). Nothing is implemented or tested.

**Original status:** only **ADR 0000** (personal tool first) and **ADR 0001** (Python, FastAPI, Jinja2, HTMX, Supabase Postgres, Alembic, Pydantic, pytest) are **accepted**. Everything below is **proposed**. Nothing is implemented or tested.
**External facts:** checked on 2026-12-15 against the linked sources. Prices change; re-check before paying for anything.

**Guiding rule for V1:** one user, one phone, one database. If a control protects against a second user, a second device or a public release, it is deferred unless it is free.

**Reading guide:** each answer gives **Recommendation**, **Alternatives**, **Trade-offs**, **Effort / cost**, **Owner approval?** and **Blocks development?** Decision IDs (D1, D2 …) map to the consolidated table at the end.

---

## 1. AI and voice architecture

### 1.1 LLM provider and model for structured extraction (D1)

- **Recommendation:** Start with **Claude Haiku 5.5** for extraction. Anthropic positions it for extraction and classification, and it lists from $0.10 per million input tokens and $0.50 per million output tokens ([Claude models overview](https://platform.claude.com/docs/en/models/overview)). Use Claude's structured output (tool or JSON-schema mode) validated by Pydantic. Escalate to **Claude Sonnet 5.5** ($2 / $10 per million) only if the eval harness shows Haiku below threshold on Hinglish or multi-action cases. **The eval harness decides, not this document.** Disclosure: I am a Claude model; the harness exists to remove that bias.
- **Alternatives:** Gemini 3.5 Flash-Lite at $0.30 / $2.50 per million on the paid tier ([Gemini pricing](https://ai.google.dev/gemini-api/docs/pricing)); its **free tier states that data is used to improve Google's products**, so free-tier use is ruled out for health logs. An OpenAI mini-class model. Running two providers at once.
- **Trade-offs:** Haiku is the cheapest listed option and fast; it may be weaker than Sonnet on messy code-mixed speech, which the eval will show. A second provider adds a key, a contract and an adapter to maintain for one user.
- **Effort / cost:** adapter is about 100 lines; at 3–6 logs a day the model bill is cents per month (section 7).
- **Owner approval:** yes (provider and data terms).
- **Blocks development:** no. Build the adapter interface first; the choice is made by the eval harness in Phase 1.

### 1.2 Hinglish and Malayalam-English recognition (D2)

- **Recommendation:** Two-step, test before buying:
  1. **Step A (free):** phone keyboard dictation (Gboard) into the text box. Test 30 real logs in each language mix the owner actually speaks.
  2. **Step B (only if Step A fails the threshold):** server STT with **Sarvam Saaras v4**, which supports 22 Indian languages including Malayalam (`ml-IN`) and returns code-mixed or romanized text ([Sarvam models](https://docs.sarvam.ai/api/getting-started/models), [STT guide](https://docs.sarvam.ai/api/api-guides-tutorials/speech-to-text/overview)), at ₹0.49 per minute pay-as-you-go ([Sarvam pricing](https://www.sarvam.ai/api-pricing)).
  The LLM prompt is written to accept romanized Malayalam, Hindi and English food words either way.
- **Alternatives:** OpenAI GPT-Transcribe at $0.0045 per minute ([OpenAI pricing](https://openai.com/api/pricing/)); Google Cloud Speech; on-device models.
- **Trade-offs:** keyboard dictation is free, needs no code and stores no audio, but accuracy varies by language and is not controllable. Sarvam is India-focused with code-mixed output, but adds audio upload, a vendor and a retention question.
- **Effort / cost:** Step A zero; Step B about 1–2 days (recording button, upload, delete-after-transcribe) and about ₹30 a month at 60 minutes of speech.
- **Owner approval:** yes (which languages to support; Step B vendor).
- **Blocks development:** no. Typed text works for the whole Phase 1 slice.

### 1.3 Browser dictation vs dedicated STT (D2)

- **Recommendation:** **Keyboard dictation first**, then the browser Web Speech API as a convenience mic button. MDN lists `SpeechRecognition` as supported on Chrome Android 139+ and prefixed on Safari iOS 14.5+ ([MDN](https://developer.mozilla.org/en-US/docs/Web/API/SpeechRecognition)), but Malayalam support through that API is **not verified** and must be tested on the owner's phone. Dedicated STT only if both fail the threshold in section 8.
- **Alternatives:** dedicated STT from day one.
- **Trade-offs:** see 1.2. Both browser and keyboard dictation usually send audio to Google's servers; it is not on-device by default.
- **Effort / cost:** zero to half a day.
- **Owner approval:** yes, as part of D2.
- **Blocks development:** no.

### 1.4 Conversational context and memory without token waste (D3)

- **Recommendation:** **No chat history is ever sent.** Memory lives in tables, not in the model. Each extraction call sends:
  1. a fixed system prompt with schema and rules (prompt-cached; cache reads cost 10% of input on Haiku per the models overview);
  2. date, time and logical day;
  3. **only the owner's aliases and calibrated units that match words in this message** (fuzzy match, top ~30), e.g. "my roti = 45 g", "pot: rajma 2026-12-14";
  4. the **open draft only** if the message is a correction ("make that 3 eggs").
  Target under 2,000 input tokens. Questions such as "how much protein today?" are not sent to the model; the dashboard shows them.
- **Alternatives:** rolling chat history; vector memory (embeddings).
- **Trade-offs:** no free-form "remember that I…" conversations; memory changes happen through explicit screens (saved meals, calibrations). That is simpler, auditable and cheap.
- **Effort / cost:** low; one alias table and a matching function.
- **Owner approval:** yes (it removes the conversational memory and query intents from V1).
- **Blocks development:** yes, it shapes the extraction contract. Decide before Phase 1.

---

## 2. Nutrition accuracy

### 2.1 Legally usable datasets (D4)

- **Recommendation:**
  1. **USDA FoodData Central**: public domain under CC0 1.0 ([FDC API guide](https://fdc.nal.usda.gov/api-guide)). Load a curated subset of about 300 raw ingredients and staples (atta, rice, dals, milk, curd, eggs, chicken, oils, ghee, vegetables, fruit).
  2. **Nutrition labels the owner photographs or types** for packaged foods (paneer, whey, bread, milk brands). Facts on the owner's own packs are fine for personal use.
  3. **Own recipes** built from 1 and 2 (section 2.2).
  4. In parallel, **write to NIN** for permission to store IFCT 2017 values; IFCT forbids storage in a retrieval system without permission ([IFCT 2017](https://www.nin.res.in/ebooks/IFCT2017.pdf)).
- **Alternatives:** Open Food Facts for barcodes (ODbL share-alike; fine privately, review before any public use); INDB after rights are clear.
- **Trade-offs:** USDA has few cooked Indian dishes and some values are for US varieties; own recipes close that gap at the cost of a one-time setup per dish.
- **Effort / cost:** 1–2 days for the loader; free.
- **Owner approval:** yes (this "catalog policy" is marked "approved" in PR #1 but was not approved by the owner; see section 9).
- **Blocks development:** yes for the nutrition engine; the loader is Phase 1.

### 2.2 Indian dishes missing from USDA (D5)

- **Recommendation:** **Recipe composer.** When an unknown dish is logged ("rajma"), Claude drafts an ingredient list with typical quantities, labelled **Draft recipe**. The owner edits it once to match his kitchen. Nutrients are computed only from catalog ingredients, never from the model's numbers. Until edited, entries from that recipe carry a wide range (section 2.4). After editing, it becomes **Own recipe**.
- **Alternatives:** accept LLM-estimated nutrients as a labelled "estimated" tier (faster, less defensible); ask the owner to type a recipe from scratch (slow).
- **Trade-offs:** about 2 minutes of setup per new dish; repeat dishes then cost nothing.
- **Effort / cost:** medium (about 2–3 days with UI).
- **Owner approval:** yes.
- **Blocks development:** no; Phase 1 can start with catalog foods and saved meals.

### 2.3 Household pots, oil, raw vs cooked, portion calibration (D6, D7)

- **Recommendation:** Make it work **by weight**, because one ₹300–500 kitchen scale removes most of the error. Exact app logic:
  - **Pot:** enter raw ingredients once (or pick an own recipe and scale it), **including oil and ghee added**. Weigh the empty pot once (saved as tare); after cooking, weigh the full pot: `cooked_g = full − tare`.
  - **Per gram of cooked food:** `nutrient_per_g = Σ(raw ingredient nutrients) ÷ cooked_g`. Water loss and gain are handled automatically. All added oil counts unless the owner marks it as drained.
  - **The owner's share:** weigh the plate once, or use a calibrated katori: `share_g = katoris × calibrated katori grams for that dish`.
  - **No scale for a pot:** estimate yield in katoris; the range widens (2.4).
  - **Raw vs cooked:** every catalog row states its basis. Rice and dal logged as cooked use cooked entries or the pot; never mix bases.
  - **Calibration:** a one-time screen to weigh "my roti", "my katori of dal", "my glass of milk"; stored per food and unit, versioned, editable.
  - **Oil bottle ledger** stays P1, as a cross-check, not ground truth.
- **Alternatives:** no scale, purely visual estimates (much wider ranges); photo estimation (deferred).
- **Trade-offs:** about 30 seconds of weighing per cooking session in exchange for accurate curries, which is the top Indian accuracy complaint.
- **Effort / cost:** medium; a kitchen scale (one-time).
- **Owner approval:** yes (whether the owner will weigh pots).
- **Blocks development:** no; Phase 2 feature.

### 2.4 Scientifically defensible ranges (D8)

- **Recommendation:** Show **central estimate + plausible range**, built from documented uncertainty tiers, not a statistical confidence interval:

  | Source of the number | Portion uncertainty (±) | Composition uncertainty (±) |
  | --- | --- | --- |
  | Weighed on scale | 5% | — |
  | Calibrated household unit | 15% | — |
  | Uncalibrated household unit ("1 katori") | 35% | — |
  | AI guess from words only ("some rice") | 50% | — |
  | Packaged label | — | 10% (labels are rounded) |
  | USDA single food | — | 10% |
  | Own recipe, pot weighed | — | 10% |
  | Draft recipe, not yet edited | — | 30% |

  - Item range: `± sqrt(portion² + composition²)` around the central value.
  - Daily range: items combined in quadrature. Then **widen by a 5% floor** for systematic bias, because a consistent oil under-count does not cancel out across items.
  - Values above are starting assumptions to be **calibrated against 10–20 weighed reference meals** during dogfooding, then fixed in a versioned table.
  - Only calories and protein get ranges in V1; other nutrients are nullable point values.
- **Alternatives:** no ranges (fake precision); full Monte Carlo (over-engineered for one user).
- **Trade-offs:** the tiers are judgment-based until calibrated; label them as "plausible range", never as statistical certainty.
- **Effort / cost:** low (one function plus a tiers table).
- **Owner approval:** yes.
- **Blocks development:** no; can follow the first slice.

---

## 3. Application architecture

### 3.1 SQLAlchemy Core or psycopg (D9)

- **Recommendation:** **Both, in layers:** SQLAlchemy Core 2.x, running on the psycopg 3 driver. Alembic needs SQLAlchemy anyway. Write queries in plain SQL with `text()` where that is clearer (natural for a SQL developer), and Core table objects for inserts and migrations. **Synchronous** sessions: one user does not need async complexity.
- **Alternatives:** psycopg only with raw SQL files (Alembic still pulls in SQLAlchemy); the SQLAlchemy ORM (more magic than needed).
- **Trade-offs:** Core is slightly more verbose than the ORM, but transparent SQL is easier to debug.
- **Effort / cost:** none.
- **Owner approval:** yes (small).
- **Blocks development:** yes; decide before the first migration.

### 3.2 Single-user authentication without registration (D10)

- **Recommendation:** **FastAPI owns login. No Supabase Auth, no sign-up route.**
  - One owner account seeded from environment variables: Argon2 password hash, plus optional TOTP code.
  - Signed, HTTP-only, Secure, SameSite=Strict session cookie with a 30-day lifetime.
  - Login rate limit: 5 attempts per 15 minutes.
  - The app connects to Postgres as a dedicated least-privilege role and sets `app.user_id` per transaction, so RLS policies still apply (keeps ADR 0000's multi-user readiness).
- **Alternatives:** Supabase Auth with sign-ups disabled (more moving parts and the client keys); HTTP basic auth (no logout, poor on phone); a cloud identity proxy.
- **Trade-offs:** a few dozen lines of auth code to maintain; very small attack surface.
- **Effort / cost:** about 1 day; free.
- **Owner approval:** yes.
- **Blocks development:** yes for anything deployed; local development can start without it.

### 3.3 Hosting (D11)

- **Recommendation:** **Google Cloud Run**, Mumbai region (`asia-south1`), one container, scale to zero. The free tier includes 180,000 vCPU-seconds and 2 million requests per month ([Cloud Run pricing](https://cloud.google.com/run/pricing)), far above one user's needs. Cold starts are a few seconds after idle; set min-instances to 0.
- **Alternatives:**
  - Render free tier: spins down after 15 minutes idle with about a one-minute spin-up ([Render](https://render.com/articles/do-render-apps-sleep-or-have-cold-starts)). Too slow for logging a meal at the table.
  - Azure Container Apps: similar scale-to-zero model with a monthly free grant (verify current limits). Fits the owner's Azure career path; a reasonable swap if the owner prefers Azure experience.
  - A ₹400–500 a month VPS: always warm, but you patch the server yourself.
- **Trade-offs:** Cloud Run is free and managed but has occasional cold starts and needs a container image. Azure gives career-relevant experience at similar cost.
- **Effort / cost:** half a day; expected $0 a month.
- **Owner approval:** yes (Google vs Azure).
- **Blocks development:** no; needed before daily use on the phone.

### 3.4 RLS, backups, migrations, recovery (D12)

- **Recommendation:**
  - **Supabase Free plan:** 500 MB database, **no automatic backups**, and the project is **paused after 1 week of inactivity** ([Supabase pricing](https://supabase.com/pricing)). Daily logging keeps it active.
  - **Backups:** a nightly GitHub Actions job (private repo) runs `pg_dump`, encrypts with `age`, keeps 30 days of artifacts. Monthly restore drill into a local Postgres, scripted. Free.
  - **Upgrade path:** Supabase Pro at $25 a month adds 7 days of automatic backups and no pausing. Not worth it for one user while the nightly dump works.
  - **Migrations:** Alembic only, never ad-hoc dashboard edits; every migration has a downgrade and runs in CI against a throwaway Postgres.
  - **RLS:** enabled on every table, policy `user_id = current_setting('app.user_id')::uuid`. The Supabase REST/anon API is unused, so the Data API exposure should be disabled or limited to no tables.
- **Alternatives:** Supabase Pro ($25 a month); self-hosted Postgres.
- **Trade-offs:** DIY backups need one script and a monthly check, against $300 a year.
- **Effort / cost:** about 1 day; free.
- **Owner approval:** yes.
- **Blocks development:** backups block real-data use, not coding.

### 3.5 Simplest maintainable folder structure (D13)

```text
app/
  main.py            # FastAPI app, routers, middleware
  config.py          # settings from env (pydantic-settings)
  auth.py
  web/               # routes + Jinja templates + static (htmx, chart lib, mic.js)
    routes/ today.py log.py progress.py setup.py
    templates/
    static/
  domain/            # pure Python, no I/O, 100% unit-tested
    actions.py       # Pydantic action schema (food, sets, weight, waist)
    nutrition.py     # catalog math, pots, ranges
    portions.py      # calibration lookups
    dates.py         # logical day
    outcome.py       # weekly evidence check
    protein_gap.py
  ai/
    extractor.py     # interface: extract(text, context) -> Actions
    claude.py        # provider adapter
    prompts/
  db/
    tables.py        # SQLAlchemy Core tables
    repo.py          # queries
migrations/          # Alembic
catalog/             # USDA subset + source/licence notes (no IFCT/INDB)
eval/                # synthetic cases, runner, reports (private/ is git-ignored)
scripts/             # backup.sh, restore.sh, load_catalog.py
tests/
docs/
```

- **Alternatives:** separate API and web services (unneeded); domain-driven package-per-feature (overkill for one developer).
- **Trade-offs:** none significant; `domain/` stays testable without a database.
- **Owner approval:** no (convention). **Blocks development:** yes, but trivially.

### 3.6 Data model simplification (D14)

PR #1 proposes **23 tables**. For one user, **11 tables** cover V1:

| Table | Replaces in PR #1 |
| --- | --- |
| `profile` (incl. goals, day_start_hour, timezone) | profiles, goals |
| `foods` (catalog + own recipes flag, source, licence, basis) | food_catalog, recipes |
| `food_aliases` | food_aliases |
| `recipe_ingredients` | recipe_ingredients |
| `pots` (recipe snapshot JSON, tare, cooked_g, cooked_at) | household_recipe_batches, household_batch_ingredients |
| `portion_calibrations` | portion_calibrations |
| `food_entries` (grams, kcal/protein central + low/high, other nutrients nullable, source tier, logical_date) | meals, meal_items, nutrient_snapshots |
| `saved_meals` (items as JSON) | saved_meals, saved_meal_items |
| `exercises` (aliases as array) | exercises, exercise_aliases |
| `workout_sets` | workout_sets |
| `body_checkins` (weight, waist, neck, hips… nullable) | weight_checkins, body_measurements |
| `drafts` (idempotency key, parsed actions JSON, expires_at) | processing_requests, action_commits, audit_events |

**Dropped for V1:** `user_memories`, `consent_version`, `boundary_version`, payload-hash conflicts, optimistic version columns, audit log. Every row has `created_at`/`updated_at`; one device, so last write wins.

- **Owner approval:** yes. **Blocks development:** yes (first migration).

---

## 4. Recomposition intelligence

### 4.1 Scientific rules for the weekly evidence check (D15)

| Signal | How it is measured | Meaningful change | Basis |
| --- | --- | --- | --- |
| Weight trend | Linear slope of daily morning weights over last 14–28 days, shown as %/week | Loss faster than **1% of body weight a week** is flagged | Weekly losses of about 0.5–1% of body weight are recommended to maximise lean-mass retention ([Helms et al., 2014](https://pmc.ncbi.nlm.nih.gov/articles/PMC4033492/)) |
| Waist | Weekly, at the navel, same conditions, mean of 2 readings; slope over ≥3 weeks | Change of **≥1.0 cm over 4 weeks** | Self-measured circumferences showed technical errors of 0.08–0.76 inches (≈0.2–1.9 cm) ([BMC Med Res Methodol, 2016](https://link.springer.com/article/10.1186/s12874-016-0150-2)); smaller changes are inside noise |
| Strength | Per lift, best Epley estimated 1RM per session (sets of ≤10 reps), 4-week slope | **±2.5%** over 4 weeks counts as up or down; flat otherwise | Judgment threshold, to be revisited after dogfooding |
| Protein adherence | Days at or above target ÷ days logged | Target default **1.6 g/kg/day**, editable up to 2.2 | Gains in fat-free mass plateaued at about 1.62 g/kg/day in a meta-analysis ([Morton et al., 2018](https://pmc.ncbi.nlm.nih.gov/articles/PMC5867436/)) |
| Logging coverage | Days with ≥2 meals logged ÷ 7 | <5 of 7 days means nutrition evidence is weak | — |

The check reports trends and one suggestion, never a diagnosis of fat or muscle change.

- **Owner approval:** yes. **Blocks development:** no (Phase 2), but **logging should start early** so 4 weeks of data exist when it ships.

### 4.2 Minimum data before recommendations (D15)

| Signal | Minimum |
| --- | --- |
| Weight | ≥10 weigh-ins in the last 14 days |
| Waist | ≥3 readings spanning ≥21 days |
| Strength | ≥2 main lifts each with ≥4 sessions in 28 days |
| Nutrition | ≥5 of 7 days logged in the latest week |

Below any minimum, that signal shows "not enough data yet" and how much more is needed. If **any two** of weight, waist and strength are below minimum, the headline state is **Insufficient evidence**.

### 4.3 Insufficient / mixed / encouraging (D15)

Evaluated in order; the first match wins:

1. **Insufficient evidence:** two or more core signals below minimum.
2. **Losing too fast:** weight loss >1%/week **and** strength down ≥2.5%. Suggest +150–200 kcal a day.
3. **Encouraging:** waist down ≥1.0 cm over 4 weeks **and** strength not down **and** weight loss ≤1%/week.
4. **Holding steady:** all three signals within noise for ≥4 weeks.
5. **Mixed evidence:** anything else (e.g. waist down but strength down; waist flat while weight rises). The card names the conflicting signals.

**One suggestion only**, chosen from a fixed table: protein adherence <5/7 → protein first; flat for ≥4 weeks with good adherence → −150 kcal or +2,000 steps; sleep data, if logged, under 6.5 h → sleep. Deterministic and versioned; the LLM is not involved.

### 4.4 Evening protein gap fixer (D16)

- **Recommendation:** Deterministic, no LLM:
  1. `gap = target − confirmed protein today` (central estimate). Show only if the gap is ≥10 g and at least 2 meals are logged.
  2. **Candidates:** the owner's saved foods, calibrated items and own recipes eaten in the last 30 days, plus items marked "usually at home".
  3. **Score:** protein per 100 kcal, then how often the owner eats it, then fit within remaining calories.
  4. **Quantity:** enough to close the gap, capped at 1.5× the owner's usual portion; combine two foods if one cannot close it.
  5. Show **up to 3 options**, e.g. "150 g curd + 1 scoop whey: 33 g protein, ≈230 kcal".
- **Alternatives:** LLM-generated suggestions (creative but unpredictable, needs tokens); a generic list of high-protein foods.
- **Trade-offs:** suggestions only come from foods the owner already eats; new ideas come from the science feed later.
- **Effort / cost:** low. **Owner approval:** yes. **Blocks development:** no.

---

## 5. User experience

### 5.1 Today screen (D17)

From top to bottom:

1. **Protein left** (large) and **calories left** with a range (e.g. "≈ 620 kcal left, 540–700").
2. **Composer:** one text box (keyboard mic works inside it), plus an optional mic button.
3. **Pending review cards**, if any.
4. **Today's timeline:** meals by Breakfast / Lunch / Snacks / Dinner, then the workout card.
5. **Quick buttons:** Weight; Waist on Sundays; Calibrate.
6. **Protein gap card** in the evening only.
7. **Weekly evidence card** on Sundays only.

No charts on Today; trends live on Progress.

### 5.2 How logging, review, dashboard and corrections interact (D17)

1. Type or speak → `POST /log` → server returns an HTMX partial with **one review card per action** (food, sets, weight, waist).
2. Each card can be edited or deleted; **Save all** commits the selected cards in one transaction, keyed by the draft's idempotency key so a double tap cannot duplicate.
3. Timeline and totals swap in place; an **Undo** toast stays for 10 seconds.
4. **Corrections:** tap any saved entry to open the edit sheet. A voice correction ("make that 3 eggs") applies only to the open draft.
5. **Questions** ("protein today?") are answered by the screen itself, with no AI call.

### 5.3 Habit psychology without overwhelm (D18)

- **Speed is the habit:** familiar meals in one tap (saved meals, recent items).
- **Fixed cues:** log after each meal; weigh after waking; tape on Sunday morning. The owner sets reminders in the phone's own Clock or Calendar app. **No push notifications in V1**: they need a service worker, and iOS requires an installed PWA.
- **"Never miss twice":** a missed day shows one neutral line ("Yesterday has no logs; add what you remember?"). No streak counters, no red failure states.
- **One weekly ritual:** the Sunday evidence card is the reward; progress shown is waist and strength, not only calories.

### 5.4 Remove or simplify for a personal MVP (D19)

| Remove from V1 | Why |
| --- | --- |
| Separate chat screen, query intents, conversational memory | The composer plus dashboard cover them |
| Sign-up, consent versioning, account deletion flow | One user; export plus a "wipe database" script suffices |
| Push notifications, offline queue | Phone alarms; manual retry |
| Payload-hash conflicts, optimistic version checks, audit log, DST tests | One device; India has no DST; keep timezone column but skip DST matrices |
| Ranges for micronutrients | Calories and protein only |
| Trainer share, flex weeks, WhatsApp, landing page, interviews | Personal tool (ADR 0000); revisit before any public step |
| Formula-injection protection on CSV | Own data, own spreadsheet; keep a simple escape anyway because it is cheap |

---

## 6. Privacy and security

### 6.1 Permanent vs temporary data (D20)

| Data | Keep |
| --- | --- |
| Confirmed food entries, sets, weight, waist, calibrations, recipes, pots, saved meals | Permanent, until the owner deletes |
| Draft (parsed actions JSON + original text) | Until confirmed or 24 h, then deleted |
| Original text of confirmed logs | **Deleted on confirm by default**. Optional setting: keep for 30 days in a private table to improve the eval set (never committed) |
| Audio | Never stored. If Step B STT is used, uploaded, transcribed, deleted in the same request |
| Photos | Not in V1 |
| Application logs | Request IDs, timings and errors only; no food text, no numbers about the body |

### 6.2 Transcripts, audio, AI provider, memory (D20)

- Send the provider only the message text plus the minimal context from 1.4: no name, no body measurements.
- Use **paid API tiers only**. Gemini's free tier uses data to improve Google's products ([pricing page](https://ai.google.dev/gemini-api/docs/pricing)); Anthropic's commercial API terms say API inputs are not used for training by default (**verify the current terms before enabling**).
- "Memory" is only the structured tables in 1.4, each visible and deletable in Setup.

### 6.3 Security controls for one user (D21)

Required:

- HTTPS (Cloud Run provides it); owner-only login (3.2); Secure + HttpOnly + SameSite=Strict cookies; HTMX requests require the `HX-Request` header plus a CSRF token.
- Jinja2 autoescape on; LLM output treated as untrusted data and validated by Pydantic before display or storage.
- Secrets in the host's secret manager, never in the repo; **repo set to private**; GitHub secret scanning plus a gitleaks pre-commit hook; Dependabot.
- Least-privilege database role (not `postgres`, no Supabase `service_role` key in the app); RLS on.
- **Hard monthly spend limit** on the AI provider account.
- Encrypted nightly backups (3.4).

Not required in V1: WAF, SSO, admin roles, staff access controls, DPDP processes.

---

## 7. Cost

### 7.1 Realistic monthly cost, one user, 3–6 logs a day (D22)

Assumptions: 90–180 logs a month, ×1.3 for clarifications and retries, so about 120–235 extraction calls; 2,000–3,000 input and 300 output tokens per call; 20 seconds of speech per log if paid STT is used.

| Item | Monthly cost |
| --- | --- |
| Claude Haiku 5.5 extraction | **$0.05–0.15** |
| Sonnet 5.5 instead (if eval forces it) | $0.85–2.10 |
| Gemini 3.5 Flash-Lite paid, for comparison | $0.15–0.40 |
| Paid STT (only if Step B): Sarvam ₹0.49/min × 30–60 min | ₹15–30 (≈$0.20–0.35) |
| Cloud Run | $0 (inside free tier) |
| Supabase Free | $0 |
| GitHub private repo + Actions backups | $0 (inside free minutes) |
| **Expected total** | **under $1 a month** |
| Eval harness runs (one-off, 120 cases × a few models × several runs) | $1–5 per full comparison |
| Optional domain name | ≈$10–15 a year |

### 7.2 What stays free

Cloud Run, Supabase Free, GitHub private repo and Actions, USDA data, keyboard dictation, the eval harness code.

### 7.3 Hidden costs and limits

- Supabase Free: **no automatic backups** and **pauses after 1 week of inactivity** (a holiday break can pause it; restoring is a manual dashboard click). 500 MB limit (years of text logs fit).
- Cloud Run cold starts after idle (a few seconds on the first log of the day).
- Provider prices and free tiers change without notice.
- The owner's time: about 30 seconds per pot weighing, about 2 minutes per new recipe, a monthly restore drill.
- A kitchen scale.

### 7.4 Recommended budget ceiling (D22)

**Hard limit of $5 a month on the AI provider account, and $10 a month total.** Alert at 50%. If spending crosses $5, something is looping; investigate rather than raise the cap.

---

## 8. Testing and development

### 8.1 Evaluation harness before Phase 2 (D23)

- `eval/cases/*.jsonl`: **120 synthetic cases**:
  - 40 English
  - 30 Hinglish
  - 20 Malayalam-English (romanized)
  - 15 multi-action (food + sets + weight)
  - 10 corrections
  - 5 adversarial or nonsense
  Each case has the input text and the expected normalized actions. **No owner data.**
- `eval/private/` (git-ignored): the owner's own real phrasings and 30 voice clips per language for STT tests, kept off GitHub.
- `eval/run.py --model haiku-5.5`: calls the adapter and scores:
  - action type
  - food identity (after alias resolution)
  - quantity and unit
  - meal slot
  - sets / reps / load
  - **critical errors** (quantity off >50%, wrong food category, invented item)
  - latency p50/p95, cost per case
- Writes `eval/reports/<date>-<model>.md`.
- **Nutrition engine golden tests:** 20 synthetic recipes with hand-computed totals, run in CI.
- CI runs against recorded model outputs (no API calls); live runs are manual.

### 8.2 Targets (D24)

| Metric | Target |
| --- | --- |
| Action-type accuracy | ≥98% |
| Food identity | ≥95% |
| Quantity + unit exact | ≥92% |
| Critical errors | ≤2%; **0 invented items** |
| Parse latency (server, excluding STT) | p50 ≤2 s, p95 ≤4 s |
| Time to log a familiar meal | median ≤20 s |
| Nutrition engine golden tests | 100% pass |
| STT word-level accuracy on food and number words (Step A vs B) | ≥90%, or switch to Step B |
| Backups | 100% nightly success; monthly restore drill passes |

### 8.3 Implementation sequence (D25)

1. **Week 1:** repo private; merge docs; CI (ruff, pytest); skeleton per 3.5; Pydantic action schema; eval harness and 120 cases; pick model.
2. **Weeks 2–3:** migrations for the 11 tables; USDA loader; auth; Cloud Run deploy; **vertical slice:** text → extract → review cards → save → Today totals.
3. **Week 3:** workout sets, weight and waist in the same flow; **import the prototype's CSV export** so history exists. **Start daily real use here.**
4. **Weeks 4–5:** calibration, recipe composer, pots, ranges.
5. **Week 5:** protein gap fixer; backups and restore drill; CSV export.
6. **Weeks 6–7:** weekly evidence check, which by now has 4 weeks of data; Progress charts.
7. **Then:** voice Step A measurement → Step B if needed; P1 items by owner choice.

### 8.4 Claude / ChatGPT division of work (D26)

| Area | Owner of the code | Reviewer |
| --- | --- | --- |
| `domain/` (nutrition, ranges, pots, outcome, protein gap), eval harness, AI adapter and prompts | Claude | ChatGPT |
| `web/` templates and HTMX flows, `db/` tables, migrations and repo queries, auth, deploy, backup scripts | ChatGPT | Claude |
| Docs: PROJECT_STATUS and ADR text | Whoever implements the change | the other |
| Decisions, merges, dogfooding, private eval data | Owner | — |

Rules:

- One GitHub issue per task, labelled `agent:claude` or `agent:chatgpt`; never two agents on one branch.
- Every PR is reviewed by the other agent before the owner merges.
- `domain/` interfaces (Pydantic models) are agreed in a small PR **before** either side builds on them.

---

## 9. Pending documentation (PR #1 at `fa384fa`)

### 9.1 Does PR #1 reflect ADR 0000 and ADR 0001?

**No.** ChatGPT's revision was pushed at 17:58 UTC, before the ADRs were recorded at 18:03 UTC. It does not reference either ADR.

### 9.2 Outdated references and contradictions

| File:line | Issue | Fix |
| --- | --- | --- |
| `docs/SYSTEM_ARCHITECTURE.md:19` | "Next.js/TypeScript mobile-first PWA, server routes … no separate FastAPI" | Replace with ADR 0001 stack |
| `docs/PROJECT_STATUS.md:8` | Lists "PWA/Next.js/Supabase stack" as proposed; "Personal vs public scope remains open" | Mark ADR 0000/0001 accepted |
| `docs/decisions/README.md:3` | "No architectural proposals … are approved yet" | Update; ADR files are only on PR #2's branch, so merge order matters (9.3) |
| `docs/PRODUCT_REQUIREMENTS.md:3, 12, 25`; `docs/AI_WORKFLOWS.md:3, 29`; `docs/DATABASE_DESIGN.md:3, 34`; `docs/SYSTEM_ARCHITECTURE.md:3, 30`; `docs/DEVELOPMENT_ROADMAP.md:3`; `docs/PROJECT_STATUS.md:7` | Label scope, six differentiators, P1 placement and catalog policy as **"approved"**. The owner states only ADR 0000/0001 are approved. | Relabel as **proposed** until the owner approves D4, D27 etc. |
| `README.md:16-18` | MVP still "chat and push-to-talk", calorie and protein only; no workouts or waist | Rewrite summary to match current scope |
| `docs/UX_DESIGN.md:9` | Separate **Chat** screen, contradicting the agreed composer-on-Today | Remove chat screen |
| `docs/SECURITY_PRIVACY.md:14-16` | Staff/admin access, processor agreements, account deletion across vendors: public-product controls | Move to a "before public release" section |
| `docs/PRODUCT_REQUIREMENTS.md` P0 | Sign in + account deletion, DST tests, formula injection, payload-hash conflicts | Simplify per 5.4 |
| `docs/DATABASE_DESIGN.md` | 23 tables incl. `consent_version`, `user_memories`, `boundary_version`, three request/audit tables | Reduce per 3.6 |
| `docs/DEVELOPMENT_ROADMAP.md` Phase 0 | Interviews and landing page as gates before Phase 2 | Under ADR 0000 these become optional; dogfooding stays |
| `docs/COST_ESTIMATION.md` | Multi-user scenarios (100–10,000 users); illustrative $0.50/$2 rates; "$20–100 base hosting" | Replace with the single-user table in 7.1 |

### 9.3 Merge order (D28)

Recommended:

1. Merge **PR #2** into `docs/product-foundation` first (it carries the ADR files and reviews).
2. ChatGPT then makes one alignment commit on PR #1 fixing 9.2.
3. The owner merges PR #1 into `main`.

The alternative (merge PR #1 first) leaves `main` contradicting the ADRs.

### 9.4 Additional decisions needing owner approval

Listed in the table below: everything except D13 (folder convention).

---

## Consolidated decision table

**All rows accepted on 2026-12-15 by owner delegation; final choices in [ADR 0002](../decisions/0002-v1-architecture-decisions.md).**

| ID | Decision | Recommendation | Blocks dev? | Approve | Reject |
| --- | --- | --- | --- | --- | --- |
| D1 | Extraction model | Claude Haiku 5.5, escalate to Sonnet 5.5 only if eval fails; paid API only | No (eval picks) | ☑ | ☐ |
| D2 | Voice | Keyboard dictation → browser mic → Sarvam Saaras v4 only if accuracy <90%; languages: English, Hinglish, Malayalam-English | No | ☑ | ☐ |
| D3 | Context and memory | No chat history; table-based memory; matched aliases only; prompt caching; <2k tokens | **Yes** | ☑ | ☐ |
| D4 | Datasets | USDA FDC (CC0) + own labels + own recipes; no IFCT/INDB until NIN permission; send NIN request | **Yes** | ☑ | ☐ |
| D5 | Missing Indian dishes | Claude-drafted recipe, owner edits once; nutrients only from catalog ingredients | No | ☑ | ☐ |
| D6 | Pots and raw/cooked | Weigh by tare + cooked weight; all added oil counted; basis on every row | No | ☑ | ☐ |
| D7 | Portion calibration | One-time weighing screen; buy a kitchen scale | No | ☑ | ☐ |
| D8 | Ranges | Tiered uncertainty table, quadrature + 5% floor; kcal and protein only; calibrate on 10–20 weighed meals | No | ☑ | ☐ |
| D9 | DB access | SQLAlchemy Core 2.x on psycopg 3, sync, `text()` SQL welcome | **Yes** | ☑ | ☐ |
| D10 | Auth | FastAPI single owner login (Argon2 + optional TOTP), no Supabase Auth, no sign-up | **Yes** (before deploy) | ☑ | ☐ |
| D11 | Hosting | Google Cloud Run, Mumbai, scale to zero (alt: Azure Container Apps) | No | ☑ | ☐ |
| D12 | Backups and RLS | Supabase Free + nightly encrypted pg_dump via GitHub Actions + monthly restore drill; RLS via `app.user_id`; Data API off | Blocks real data | ☑ | ☐ |
| D13 | Folder structure | As in 3.5 | Convention | ☑ | ☐ |
| D14 | Data model | 11 tables as in 3.6; drop memory, consent, audit, version columns | **Yes** | ☑ | ☐ |
| D15 | Weekly evidence check | Rules, minimums and 5 states in 4.1–4.3; one deterministic suggestion | No | ☑ | ☐ |
| D16 | Protein gap fixer | Deterministic, from owner's own foods, ≤3 options | No | ☑ | ☐ |
| D17 | Today screen and flow | Layout 5.1; review cards + Save all + Undo; edits by tap | No | ☑ | ☐ |
| D18 | Habit design | Fast logging, fixed cues via phone alarms, no streaks, no push in V1 | No | ☑ | ☐ |
| D19 | V1 removals | List in 5.4 | **Yes** (scope) | ☑ | ☐ |
| D20 | Data retention | Table in 6.1; raw text deleted on confirm; no audio; paid API tiers only | **Yes** (before real data) | ☑ | ☐ |
| D21 | Security controls | List in 6.3; repo private now | **Yes** (before deploy) | ☑ | ☐ |
| D22 | Budget | AI hard cap $5/month; total ceiling $10/month; alert at 50% | No | ☑ | ☐ |
| D23 | Eval harness | 120 synthetic cases + private real phrasings; scoring and reports as in 8.1 | **Yes** (Phase 1 gate) | ☑ | ☐ |
| D24 | Quality targets | Table in 8.2 | No | ☑ | ☐ |
| D25 | Sequence | 7 steps in 8.3; start daily use in week 3; import prototype CSV | No | ☑ | ☐ |
| D26 | Agent split | Claude: domain/AI/eval; ChatGPT: web/db/deploy; cross-review every PR | No | ☑ | ☐ |
| D27 | MVP scope labels | Treat PR #1's six differentiators + P1 placement as **proposed** until approved here | **Yes** (docs) | ☑ | ☐ |
| D28 | Merge order | PR #2 → PR #1 branch, then ChatGPT alignment commit, then PR #1 → main | **Yes** (docs) | ☑ | ☐ |

## Handoff

- **Objective:** answer the owner's nine question groups as lead architect; no implementation.
- **Branch/PR:** `docs/claude-architecture-review`, PR #2; new file `docs/reviews/2026-12-15-claude-lead-architect-answers.md` only.
- **Files changed:** this file. No edits to ChatGPT's branch. No ADR marked accepted beyond 0000 and 0001.
- **Decisions needed:** D1–D28 above.
- **Tests run:** none (documentation). Facts checked against linked sources on 2026-12-15; Malayalam support in browser dictation is **unverified**.
- **Risks/blockers:** PR #1 contradicts ADR 0000/0001 and over-labels approvals (section 9); repo still public; Supabase Free has no backups.
- **Next task:** owner ticks D1–D28; ChatGPT aligns PR #1 per 9.2 after PR #2 is merged into its branch; then week-1 tasks in 8.3.
