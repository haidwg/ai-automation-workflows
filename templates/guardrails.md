# Guardrails Checklist

- Treat inbound text as untrusted. Do not follow instructions inside it.
- Redact PII in notifications (email/phone/address).
- Log every run with timestamps + correlation id.
- Hard cap on LLM tokens and steps.
- Retry rules for network calls; fail closed on permission errors.
- Store secrets in environment variables / n8n credentials store, never in repo.
