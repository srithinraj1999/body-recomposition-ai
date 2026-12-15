# Operating cost model — indicative, verify before purchasing

As of 2026-12-15 these are **scenario planning assumptions**, **not live vendor quotes**. Provider pricing and free tiers change; collect current quotes before committing. All currency values USD/month excluding tax and payment fees.

## Unit economics assumptions
- 30 logs per active user/month (1/day).
- Speech per log: 20 seconds = 0.333 minutes.
- LLM extraction per log: 1,000 input tokens + 200 output tokens (including prompts/context).
- Illustrative STT price: $0.006/minute (**assumption**, not vendor quote).
- Illustrative extraction price: $0.50/million input tokens and $2.00/million output tokens (**assumptions**).
- Hosting/base DB/monitoring: $20–100 per month (**planning range**, may be less during prototype).
- Does not include voice TTS, embeddings, paid nutrition databases, taxes, customer support, excessive retries or transcription-heavy chatting.

## Illustrative variable cost
- STT per log: 0.333 × $0.006 ≈ **$0.0020**.
- LLM per log: 1,000/1M × $0.50 + 200/1M × $2 = **$0.0009**.
- Variable cost/log ≈ **$0.0029** before retries and overhead.

| Monthly active users | Logs/month | Variable inference cost/month | Plus illustrative base |
|---:|---:|---:|---:|
| 100 | 3,000 | $8.70 | ~$29–109 |
| 1,000 | 30,000 | $87 | ~$107–187 |
| 10,000 | 300,000 | $870 | ~$890–970 |

## Required production diligence
Measure actual audio duration, prompt/token size, STT success rate, regional latency, voice adoption, concurrency, API minimums, hosted database/storage egress, vendor rate limits, free tier restrictions and catalog licensing.

## Cost controls
- Cache validated food mappings and repeat meals with consent.
- Choose the lowest-cost model that passes quality tests.
- Bound request sizes; use server-side quotas and alerts.
- Avoid speaking audio responses unless there is clear user value.
- Support text-only fallback and evaluate on-device transcription where feasible.
