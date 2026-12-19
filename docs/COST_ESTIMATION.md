# Operating cost model — v0.2 (proposed planning scenarios)

2026-12-15: illustrative assumptions, not vendor quotes or approved budget. USD/month excluding taxes/payment fees.

## Unit assumptions
- 3,000 input + 200 output tokens per extraction, including context; mixed actions may exceed this.
- Illustrative LLM rates $0.50/M input and $2/M output: $0.0019/extraction.
- Optional paid STT: 20 seconds at $0.006/minute = $0.002/log. Dictation scenario assumes zero direct STT API charge, not guaranteed zero vendor cost or on-device processing.
- One extraction per log before retries/clarifications; base hosting/DB/monitoring $20–100/month illustrative, not a scale guarantee.

| Logs/user/month | Extraction/user | Added paid STT/user | Combined/user |
|---:|---:|---:|---:|
| 30 | $0.057 | $0.060 | $0.117 |
| 90 | $0.171 | $0.180 | $0.351 |
| 150 | $0.285 | $0.300 | $0.585 |

| Active users (90 logs each) | Extraction only | With paid STT | Plus base, dictation / paid STT |
|---:|---:|---:|---:|
| 100 | $17.10 | $35.10 | $37.10–117.10 / $55.10–135.10 |
| 1,000 | $171 | $351 | $191–271 / $371–451 |
| 10,000 | $1,710 | $3,510 | $1,730–1,810 / $3,530–3,610 |

Illustrative 20–50% variable overhead for retries/clarification/insights: at 1,000 users and 90 logs, extraction $205.20–256.50 or paid STT combined $421.20–526.50 before base. This is a sensitivity scenario, not a measured forecast. Hosting may grow with scale. Excludes catalog licensing, egress, support, taxes, TTS, embeddings and evaluation runs unless separately budgeted.

## Controls and validation
Measure cost per successful confirmed log, audio duration, prompt/output size, mixed-action frequency, retry/clarification rate, weekly insights and actual hosting limits. Use deterministic queries/calculations where possible, bounded context, confirmed-food caching, quotas, spend alerts and manual fallback. Verify provider pricing, retention, region and free-tier limits before purchase. Consumer ChatGPT/Claude subscriptions do not imply app API credits. Owner approves provider and hard monthly budget; neither approved yet.
