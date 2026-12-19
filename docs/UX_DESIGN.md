# User experience and habit design — proposal v0.1

## North-star interaction
One prominent microphone button, a visible text alternative, and a simple daily dashboard. No overwhelming form on the home screen.

## Screens
1. **Today:** current kcal/protein *estimates*, progress toward optional goals, latest meals, quick-add mic/text.
2. **Log preview:** recognized foods, editable quantities, portion assumptions, estimate labels and large Confirm button.
3. **Chat:** natural-language logging, corrections, question answering and surfaced actions; no endless hidden state.
4. **History:** day/week navigation, edits and deletion.
5. **Progress:** weekly average trends, optional check-ins and nonjudgmental observations.
6. **Preferences & privacy:** daily goals, units, saved repeat meals, memory controls, data export/delete.

## Key flows
**First run:** welcome -> explanation of what AI can/cannot infer -> optional goal -> ask permission for mic only when tapped -> first demo log.
**Typical day:** tap mic -> speak -> review transcript/food portions -> confirm -> updated dashboard.
**Ambiguity:** show one targeted clarification rather than many questions; allow `Use estimate` or manual amount.
**Correction:** tap meal or say `change lunch to 2 chapatis` -> show proposed edit -> confirm -> new total.
**Returning:** quick suggestions based on *opted-in* saved meals with a one-tap edit.

## Habit principles
- Reward completing a log, not hitting restrictive numbers.
- Offer weekly reflection and practical suggestions; avoid guilt, shame and punitive streaks.
- Keep uncertain estimates clearly marked; include a trust-building `How calculated?` affordance.
- Make logging under 30 seconds an aspiration **to validate**, not a product guarantee.

## Accessibility and inclusion
Tap/text alternative to microphone; screen-reader labels; large touch targets; contrasting colors; avoid color-only signals; respect reduced motion. Initial food vocabulary should cover common Indian meals while supporting international foods.

## Research questions
Which terms do people naturally use for portions? How much correction friction is tolerable? Which dashboard makes data *useful* instead of obsessive?
