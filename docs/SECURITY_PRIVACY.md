# Security and privacy baseline — proposal v0.1

Nutrition histories and voice samples can reveal sensitive personal information. Build privacy controls before inviting real users.

## Principles
- Collect only what the feature needs; user-controlled opt-in memory.
- Explicit microphone permission and clear disclosure for cloud transcription/AI processing.
- Do not retain original audio by default. For failures, discard promptly and let the user retry.
- Encrypt in transit, encrypt managed storage at rest, separate dev/prod and use a secret manager.
- Store minimal operational logs. No raw audio, meal transcripts, health metrics or auth tokens in log aggregation.
- Authenticate all endpoints; authorize every row by user and test tenant isolation.
- Apply rate limits, file type/size validation, injection defense, idempotency and abuse monitoring.
- Implement export, deletion and the ability to inspect/edit/forget saved memories.
- Document data processor agreements, retention, third-party AI data flows, regional hosting and local legal requirements before launch.
- Restrict staff/admin access; audit privileged operations; backups must have documented retention and purge behavior.
- Provide account deletion handling across database, storage, vendors and backups consistent with published retention policy.

## Threat model starter
Cross-user data leakage; prompt injection; malicious audio payloads; duplicated billing; exposed keys; model outputs mistaken for facts; unauthorized history exports; over-retained voice clips; leaked error logging.

## Pre-release checklist
Privacy notice and consent UX; threat model review; row-level authorization tests; retention schedule; deletion/export end-to-end tests; production secret rotation; dependency scanning; restore drill; incident response procedure.

**No medical diagnosis or clinical claims.** If future features involve regulated medical guidance, seek specialist review before expanding scope.
