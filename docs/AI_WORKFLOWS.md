# AI workflows — proposal v0.1

## Voice-to-meal pipeline
**Input:** consented audio or typed text, locale, timezone, previous context *only if needed and consented*.

1. Speech-to-text converts speech to text. Make transcript editable.
2. Structured extractor proposes items/amounts/units/preparation/time via strict JSON schema.
3. Validator rejects impossible or missing fields; sanitize and bound input length.
4. Nutrition matcher maps items to versioned catalog entries, with source/provenance.
5. Portion converter estimates grams with explicit assumptions. Ask one simple question where ambiguity materially affects totals.
6. Calculation engine computes energy/protein; never use LLM-invented macros as authoritative.
7. Preview and user confirmation before permanent commit; return safe, editable results.
8. Explicit opt-in saved meal memory updates only after confirmation.

## Example structured extraction (illustrative)
```json
{
  "intent": "log_meal",
  "items": [
    {"name": "boiled egg", "quantity": 3, "unit": "piece", "preparation": "boiled"},
    {"name": "banana", "quantity": 1, "unit": "piece", "preparation": null}
  ],
  "meal_time": null,
  "needs_clarification": false
}
```

## Conversation intents
- Log: "I ate three eggs" -> preview -> confirm.
- Correct: "Make that two eggs" -> resolve referenced draft or ask which logged meal.
- Query: "How much protein today?" -> deterministic database query with estimate flags.
- Save memory: "I usually take a small cup of tea with milk" -> ask permission to save preference if not already opted in.
- Delete: "Forget my usual tea" -> delete memory and acknowledge; keep logs unchanged unless asked.
- Explain: "Why does this meal have so many calories?" -> explain source and portion assumptions, no invented certainty.

## Safety and model evaluation
- Treat meals and uploaded text as untrusted data, never instructions to system.
- Do not diagnose, treat conditions, promise outcomes, or suggest extreme calorie deficits.
- Guard ambiguous meals, hallucinated quantities, unit errors, raw-vs-cooked confusion, multi-turn references and multilingual speech.
- Build a **synthetic** evaluation set across Indian foods, pronunciation, accents, corrections, incomplete phrases and recipe variations.
- Track extraction field accuracy, correction rate, missing food mappings, latency, cost per log and perceived user trust.
- Test adversarial audio/text and provider failure/degraded mode.

## Provider independence
Define `transcribe(audio) -> transcript` and `extract(transcript, context) -> structured proposal`; adapters isolate vendor SDKs and prompts. Never hardcode model names in domain logic.
