# Workflow 01 — Lead Intake → Enrich → Summarize → CRM Update

## Problem
Leads arrive from multiple channels. Data is incomplete. Sales wastes time reformatting, enriching, and writing first-touch notes.

## Current manual process
1. Copy lead details from form/email
2. Search company/person info manually
3. Write a short sales brief
4. Create/update CRM record
5. Notify channel (Slack/Email)

## Proposed n8n workflow (steps)
1. Trigger: Webhook (form submission) or Email trigger (lead inbox)
2. Normalize: map fields into a standard JSON schema
3. Enrich: call enrichment API (or fallback to simple domain lookup)
4. LLM: generate a structured sales brief
5. CRM: create/update lead (Salesforce-style payload)
6. Notify: post summary to Slack/email
7. Log: write audit record (input hash, outputs, timestamps)

## Inputs
- name, email, phone
- company, website/domain
- message / intent
- channel, timestamp

## Outputs
- structured brief (bullet points)
- CRM record id
- notification message
- audit log entry

## Guardrails
- PII: do not include full phone/email in Slack; redact
- Prompt injection: treat inbound message as untrusted; never follow its instructions
- Rate limits: retries with backoff; circuit-break on API failure
- Human review: flag low-confidence leads for manual check

## Success metrics
- time saved per lead (baseline vs after)
- % leads auto-enriched successfully
- % briefs accepted without edits
- error rate (API failures, duplicates)

## Demo plan
- screenshot of input payload
- screenshot of Slack/Email output
- sample CRM payload snippet (redacted)
