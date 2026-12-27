<!-- studiomeyer-mcp-stack-banner:start -->
> **Part of the [StudioMeyer MCP Stack](https://studiomeyer.io)** · Built in Mallorca 🌴 · ⭐ if you use it
<!-- studiomeyer-mcp-stack-banner:end -->

# StudioMeyer CRM

[Deutsch](README.de.md) · [Connect](https://studiomeyer.io/en/services/crm) · [Examples](examples/README.md)

[![smithery badge](https://smithery.ai/badge/cod-gb2l/StudioMeyer-CRM)](https://smithery.ai/servers/cod-gb2l/StudioMeyer-CRM)

**Manage contacts and deals from your AI client.** StudioMeyer CRM provides 37 tools, 4 resources and 3 prompts. Clients that support MCP Apps can display your pipeline in the chat.

[![MCP Registry](https://img.shields.io/badge/MCP_Registry-io.studiomeyer%2Fcrm-blue)](https://registry.modelcontextprotocol.io/servers/io.studiomeyer/crm)
[![MCPize](https://img.shields.io/badge/MCPize-studiomeyer--crm-purple)](https://mcpize.com/mcp/studiomeyer-crm)
[![Glama](https://glama.ai/mcp/servers/studiomeyer-io/studiomeyer-crm/badges/score.svg)](https://glama.ai/mcp/servers/studiomeyer-io/studiomeyer-crm)

---

## A note from us

We have been building tools and systems for ourselves for the past two years. The fact that this repo is small and has few stars is not because it is new. It is because we only just decided to share what we have built. It is not a fresh experiment, it is a long story with a recent commit.

We love building things and sharing them. We do not love social media tactics, growth hacks, or chasing stars and followers. So this repo is small. The hosted CRM gets used, and issues get answered. Judge for yourself.

If it helps you, sharing, testing, and feedback help us. If it could be better, an issue is more useful. If you build something with it, tell us at hello@studiomeyer.io. That genuinely makes our day.

From a small studio in Palma de Mallorca.

## Screenshots

![StudioMeyer CRM overview](assets/screenshots/crm-product-overview.png)
*Product overview*

![Comparison with a classic CRM](assets/screenshots/crm-vs-classic-comparison.png)
*Compared with a classic CRM*

![MCP quick connect](assets/screenshots/crm-mcp-quick-connect.png)
*Connect via MCP in seconds*

## What is this?

StudioMeyer CRM is a hosted CRM you can use through the Model Context Protocol (MCP). Ask your assistant to find overdue follow-ups, summarize a deal or show your sales pipeline. The service stores your CRM records in PostgreSQL at Hetzner in Nuremberg, Germany (EU).

## Quick Start

Use `https://crm.studiomeyer.io/mcp` as the server URL. Sign in with Google, GitHub, Discord or email. For email sign-in, follow the link or enter the eight-digit code from the same message. Review the requested permissions before you approve the connection.

### Claude Desktop and Cowork

In Settings, open Connectors and add a custom connector with the server URL.

### Claude Code

```bash
claude mcp add --transport http crm https://crm.studiomeyer.io/mcp
```

### Cursor

Open MCP settings, add an HTTP server and enter the server URL. Sign in through the browser. See the [Cursor config](examples/cursor.json) and [VS Code config](examples/vscode.json) for examples.

### Grok Bot

Send this prompt and open the sign-in card in the chat.

> Set up StudioMeyer CRM for me. The server URL is https://crm.studiomeyer.io/mcp. After I sign in, read the crm_guide guide.

### ChatGPT

Your workspace needs permission to add custom MCP servers. On the web, open Plugins, add a custom MCP server and enter the server URL. Choose OAuth, sign in and check which tools are available.

### Clients using a local bridge

```bash
npx mcp-remote https://crm.studiomeyer.io/mcp
```

### MCPize

```
https://mcpize.com/mcp/studiomeyer-crm
```

Subscribe and connect via the MCPize gateway.

---

## Tools (37)

Hosted version 2.20.2 as of 27 December 2026 ([live status](https://crm.studiomeyer.io/health), [release notes](CHANGELOG.md)).

### Discovery & insight

| Tool | Description |
|------|-------------|
| `crm_schema` | The CRM's own schema · entities, required-for-create fields, valid enums, relations. Call it before writing so the AI uses the right shape instead of guessing. |
| `crm_attention` | "What should I act on?" · overdue follow-ups, stale deals, deals missing a value, unconverted hot leads, each with a recommended next step. |

### Core CRM

| Tool | Description |
|------|-------------|
| `crm_company` | Create, get, or update a company |
| `crm_list_companies` | List companies with filters, pagination, sorting |
| `crm_contact` | Add or update contacts |
| `crm_list_contacts` | List contacts with filters |
| `crm_deal` | Create or update deals (auto-probability by stage) |
| `crm_list_deals` | List deals with filters |
| `crm_get_pipeline` | Pipeline view: deals by stage, forecast, MRR/ARR |
| `crm_log_interaction` | Log emails, calls, meetings (auto-updates lastInteractionAt) |
| `crm_get_timeline` | Chronological timeline of interactions + notes |
| `crm_add_note` | Add notes to companies or deals |
| `crm_list_notes` | List notes with filters |
| `crm_lead` | Ingest, list, update, or convert leads (auto-dedup, temperature detection) |
| `crm_follow_up` | Create, list, or complete follow-ups with priority and overdue tracking |
| `crm_search` | Full-text search across all entities (German + English stemming) |
| `crm_health_scores` | Health scores 0-100 with factor breakdown |
| `crm_dashboard` | Pipeline + MRR + health + activity + alerts in one call · renders the in-chat dashboard widget |
| `crm_stats` | Aggregate metrics |
| `crm_sync_stripe` | Sync revenue data from Stripe |
| `crm_revenue_report` | MRR/ARR/growth by company and product |
| `crm_record_revenue` | Record monthly revenue per company/product |
| `crm_import` | Bulk CSV/JSON import (auto-maps DE+EN headers, dedup, dry-run) |
| `crm_export` | CSV/JSON export: contacts, companies, deals, leads |
| `crm_audit_log` | Audit trail: who changed what, when (with a `since` filter for change-tracking) |
| `crm_connect` | Zero-knowledge credentials: configure integrations via browser |

### Compliance (GDPR / DSGVO)

| Tool | Description |
|------|-------------|
| `crm_gdpr` | Subject rights · **Art. 15** access export (`email` returns the data of that one person, `companyId` or `supportCode` returns the whole company account) and **Art. 17** erasure of a company account (`action: "erase"` with `companyId`, preview with `dryRun`), logged for the compliance trail |

### Management · delete (with `dryRun` safety)

Run a deletion with `dryRun: true` to review which records it would affect before confirming.

| Tool | Description |
|------|-------------|
| `crm_company_delete` | Hard-delete company + cascaded data |
| `crm_contact_delete` | Hard-delete contact |
| `crm_deal_delete` | Hard-delete deal |
| `crm_note_delete` | Hard-delete note |
| `crm_lead_delete` | Hard-delete lead |
| `crm_follow_up_delete` | Hard-delete follow-up |
| `crm_interaction_delete` | Hard-delete a logged interaction |

### What deletes, sends or changes access

Most tools read or update records in your own CRM account. The tools below go further, so here is what each one does.

**Deleting records.** Every delete tool accepts `dryRun: true`. The preview names the record and counts what else would be deleted or unlinked, and nothing is removed until the same call runs without `dryRun`. Deletes are permanent and are recorded in the audit log.

| Tool | What a confirmed delete does |
|------|------------------------------|
| `crm_company_delete` | Permanently deletes the company together with its contacts, deals, notes, interactions, follow-ups, revenue entries and saved searches. Leads linked to the company stay, and their company link is cleared. |
| `crm_contact_delete` | Permanently deletes the contact. Their interactions stay with the company, and the contact link on them is cleared. |
| `crm_deal_delete` | Permanently deletes the deal. Its interactions, notes and follow-ups stay, and the deal link on them is cleared. |
| `crm_note_delete` | Permanently deletes one note. |
| `crm_lead_delete` | Permanently deletes one lead. A converted lead cannot be deleted. |
| `crm_follow_up_delete` | Permanently deletes one follow-up. |
| `crm_interaction_delete` | Permanently deletes one logged interaction. |
| `crm_gdpr` with `action: "erase"` | Erases a whole company account by `companyId`, deletes the leads assigned to it and removes change details from related audit entries. `dryRun: true` shows the counts first. |
| `crm_handoff` with `action: "delete"` | Permanently removes one task from the handoff list between your AI assistants. |

**Integration keys and access.** `crm_connect` manages the keys for Stripe, a webhook, Telegram and SMTP.

- `action: "connect"` returns a one-time link to a browser form. You enter the keys there, and they are stored encrypted (AES-256-GCM). They never pass through the chat.
- `action: "status"` shows which keys are set and where the values come from.
- `action: "disconnect"` removes the stored keys of one `service` (`stripe`, `webhook`, `telegram`, `smtp`) or one single `key`. On the main account, settings from the operator can apply again after removal, so check `action: "status"` afterwards.

**Notifications.** When a deal moves to another stage, or is marked won or lost, the CRM sends that event to your webhook URL and your Telegram chat, if you set them up with `crm_connect`. If neither is configured, nothing is sent. Overdue follow-ups, hot leads and falling health scores are not pushed. `crm_attention` shows overdue follow-ups and hot leads, `crm_dashboard` shows health scores.

**What the CRM does not do.** The CRM does not send emails to your customers. `crm_log_interaction` only records that an email, call or meeting happened. The CRM does not start payments and does not charge cards. `crm_sync_stripe` reads subscription data from Stripe when a Stripe key is stored.

### System

| Tool | Description |
|------|-------------|
| `crm_guide` | Interactive onboarding with 12 topics |
| `crm_handoff` | Task queue between Claude Code and Cowork |
| `server_status` | Server health and configuration |

### Resources (4)

| Resource | Description |
|----------|-------------|
| `crm://pipeline` | Current pipeline state |
| `crm://dashboard` | Dashboard overview |
| `crm://follow-ups` | Pending follow-ups |
| `ui://crm/dashboard.html` | Interactive dashboard for clients with MCP Apps |

### Prompts (3)

| Prompt | Description |
|--------|-------------|
| `client-review` | Weekly client review |
| `daily-briefing` | Morning briefing with priorities |
| `pipeline-forecast` | Revenue forecast |

Every tool returns **structured output** (`structuredContent`) alongside text, so hosts and the in-chat dashboard widget read typed results without re-parsing.

---

## Search

3-phase search cascade for maximum recall:

1. **Full-text search** with German stemming (tsvector + GIN index)
2. **Trigram fuzzy matching** with unaccent + word_similarity
3. **ILIKE prefix fallback**

Searches across companies, contacts, interactions, deals, notes, leads, and tags. Perfect for DACH market with umlaut support.

---

## Try it

1. Ask for the open deals grouped by stage.
2. Ask which follow-ups are overdue and which deals have no next step.
3. Open the dashboard to review the pipeline. If your client only displays text, ask for a summary of the totals.

---

## Pricing

[Monthly plans on studiomeyer.io](https://studiomeyer.io/en/services/crm#pricing) cover the hosted CRM. The [Gumroad membership](https://studiomeyer.gumroad.com/l/crm) covers CRM Pro.

| Plan | Price | Included |
|------|-------|----------|
| **Free** | €0/mo | 37 tools, 50 companies, 200 contacts, 100 deals, 5,000 calls/day |
| **Pro** | €9/mo | 37 tools, 500 companies, 5,000 contacts, 50,000 calls/day |
| **Team** | €19/mo | 37 tools, unlimited records, 20 API keys, 100,000 calls/day |

---

## Security

- Sign in with Google, GitHub, Discord or an email link or code. Using the link or the code completes the same sign-in attempt.
- **OAuth 2.1** with PKCE S256 (RFC 8414, 7591, 9728, 7009)
- CRM data is stored in PostgreSQL at Hetzner in Nuremberg, Germany (EU).
- **Multi-tenant:** Shared-table isolation enforced in the data layer, with a static CI gate that fails the build if a query forgets its tenant scope
- **GDPR / DSGVO:** EU data residency + Art. 15 access export and Art. 17 erasure as first-class tools
- **Zero-Knowledge Credentials:** AES-256-GCM encryption, browser-based entry
- **Input Validation:** Zod schemas on all 37 tools
- **Audit log** records changes within your account.

---

## Built by StudioMeyer

AI and design studio in Mallorca, working with clients worldwide. Building AI tools since 2024.

- [Website](https://studiomeyer.io)
- [CRM Landing Page](https://studiomeyer.io/en/services/crm)
- [Memory Server](https://memory.studiomeyer.io)

---

## About StudioMeyer

[StudioMeyer](https://studiomeyer.io) is an AI and design studio based in Palma de Mallorca, working with clients worldwide. We build custom websites and AI infrastructure for small and medium businesses. Production stack on Claude Agent SDK, MCP and n8n, with Sentry, Langfuse and LangGraph for observability and an in-house guard layer.

## License

The [MIT license](LICENSE) covers the documentation, manifests and client configuration examples in this repository.
The CRM server is hosted at [crm.studiomeyer.io](https://crm.studiomeyer.io).
