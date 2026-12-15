# Product requirements — draft v0.1

## P0 — MVP user stories
1. As a user, I can sign in and set optional goals, unit preferences and timezone.
2. As a user, I can press and hold/tap to record a meal description; I can also type it.
3. I can inspect/edit the transcript before committing an entry.
4. I see parsed food items, quantities, units, assumed preparation and confidence.
5. The app clarifies materially ambiguous portions instead of silently inventing quantities.
6. I can accept, correct, undo and delete a meal entry; repeated submissions do not duplicate it.
7. I see calories and protein for the day, with assumptions and uncertainty clearly indicated.
8. I can see meal history, recent patterns and simple weekly progress.
9. I can explicitly save/edit/forget repeat meals and preferences.
10. I can export and delete my data; voice recordings are not kept by default.

## Functional acceptance examples
- “Three boiled eggs and a banana for breakfast” creates two item candidates with a timestamp. User can edit food/quantity before save.
- “Two chapatis with paneer curry” prompts or uses clearly labeled portion assumptions; does not claim a precise paneer weight.
- “Actually it was four eggs” updates the existing entry rather than creating a duplicate.
- Retry of the same request id produces the same committed meal ID.
- Changing timezone does not silently shift historical meal ownership without explicit date rules.
- Food nutrition values include a source/version; calculations are deterministic given the same inputs.

## Nonfunctional targets (hypotheses to test)
- Mobile-first, readable and keyboard accessible.
- Common log actions in a few interactions; no forced voice permissions for typed logs.
- Server-side authorization for every user-owned resource.
- Alerting for repeated inference failures, without storing raw private meal transcripts in logs.
- Reasonable latency budget with voice and extraction times measured separately.
- Degraded mode: typed entry/manual food search when speech or LLM unavailable.

## Out of scope for initial release
Wearables, camera estimate, medical analysis, meal delivery, automatic grocery purchasing, social sharing, personalized therapeutic diets, calorie expenditure guarantees.

## Open product decisions
See docs/decisions/README.md. All thresholds/targets need user testing.
