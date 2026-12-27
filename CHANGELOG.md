# Changelog

## 2.20.2 · 27 December 2026

- The [public agent card](https://crm.studiomeyer.io/.well-known/agent-card.json) and [llms.txt](https://crm.studiomeyer.io/llms.txt) describe the Stripe sync as it works: `crm_sync_stripe` reads active subscriptions and changes nothing in Stripe. The agent card also names the inputs of the health score and says that scores trigger no messages.
- The [connector guide](README.md#what-deletes-sends-or-changes-access) says that `crm_attention` shows overdue follow-ups and hot leads and `crm_dashboard` shows health scores.
- The 2.13.0 entry below now describes deletes as they work: they are permanent, and the audit log keeps no deleted content.

## 2.20.1 · 27 December 2026

- The [connector guide](README.md#what-deletes-sends-or-changes-access) says what each delete tool removes or keeps, when the CRM sends a notification, and how `crm_connect` stores and removes integration keys.
- The [public agent card](https://crm.studiomeyer.io/.well-known/agent-card.json) shows the current monthly prices.
- The hosted service runs under its own unprivileged user.

## 2.20.0 · 25 December 2026

The hosted service provides 37 tools, 4 resources and 3 prompts as documented in the [connector guide](README.md#tools-37).

- A subject access export with `crm_gdpr` and an email address returns the records associated with that person across companies. Records that cannot be attributed automatically are counted for manual review. See the [CRM whitepaper](https://studiomeyer.io/en/services/crm/whitepaper) for the documented change from 2.19.3.
- CRM data is stored in PostgreSQL at Hetzner in Nuremberg, Germany (EU).

## 2.17.1

The hosted service checks export and preview options, preserves company fields in CSV files and detects duplicate phone numbers across different formats. You can read a company by ID without making an edit.

## 2.13.0 · July 2026

- **Agent-native tool surface**. 37 tools covering companies, contacts, deals, leads, notes, follow-ups, interactions, health scores, revenue analytics and an audit trail, plus a schema-discovery tool so an assistant can learn the data model instead of being told.
- **GDPR subject rights as tools, not tickets**. `crm_gdpr` handles Article 15 access export and Article 17 erasure, with a `dryRun` preview of the cascade before anything is removed. Hosted in Nuremberg, Germany (EU).
- **Interactive in-chat dashboard**. `crm_dashboard` renders pipeline, MRR, health buckets and alerts directly in the conversation, with no separate login to check where things stand.
- **Safer deletes**. every delete accepts `dryRun: true` to preview exactly what would be removed. Deletes are permanent. The audit log records that a record was deleted, not its content.
- **Stripe revenue sync**. `crm_sync_stripe` reconciles revenue against Stripe.
- **Security and reliability hardening.** No action needed on your side.
- **German and English search stemming**, for DACH-market contact and company names.

Free tier: 50 companies and 200 contacts.

## 1.0.0

Initial public release.
