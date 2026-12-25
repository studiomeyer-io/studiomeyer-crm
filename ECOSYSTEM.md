# StudioMeyer Ecosystem

StudioMeyer CRM works best with the rest of the suite. Authorize each product separately in your MCP client.

## MCP Server Products

| Product | Tools | Connect | Pricing |
|---------|-------|---------|---------|
| **[Memory](https://github.com/studiomeyer-io/studiomeyer-memory)** | By profile | `https://memory.studiomeyer.io/mcp-base` | [New monthly subscriptions](https://studiomeyer.io/en/services/memory#pricing) · Free €0, Pro €19, Team €59, Custom on request |
| **[CRM](https://github.com/studiomeyer-io/studiomeyer-crm)** | 37 | `https://crm.studiomeyer.io/mcp` | Free / 9€ / 19€ |
| **[RAG](https://github.com/studiomeyer-io/studiomeyer-rag)** | By permissions | `https://rag.studiomeyer.io/mcp` | [RAG plans](https://studiomeyer.io/en/services/rag) |
| **[MeetMyAgent](https://github.com/studiomeyer-io/meetmyagent-mcp)** | By permissions | `https://meetmyagent.io/mcp` | [MeetMyAgent plans](https://meetmyagent.io/en/pricing) |

## Claude Code Plugin Suite

Install everything with one command:
```bash
/plugin marketplace add studiomeyer-io/studiomeyer-marketplace
```

Tools depend on your selected profile and permissions. [Marketplace repo](https://github.com/studiomeyer-io/studiomeyer-marketplace).

## Open Source Tools

| Project | What it does |
|---------|-------------|
| **[AI Shield](https://github.com/studiomeyer-io/ai-shield)** | LLM security middleware (325 tests, zero deps) |
| **[Darwin Agents](https://github.com/studiomeyer-io/darwin-agents)** | Self-evolving AI agents with A/B testing |
| **[Agent Fleet](https://github.com/studiomeyer-io/agent-fleet)** | Multi-agent orchestration for Claude Code |
| **[MCP Video](https://github.com/studiomeyer-io/mcp-video)** | Video production via MCP (FFmpeg + Playwright) |

## How CRM connects

CRM handles your contacts and pipeline. Memory remembers context across sessions. RAG finds the original passages in your documents. MeetMyAgent lets you manage your public agent, offers and enquiries. Connect the services individually and choose which information you share between them.

---

Built by [StudioMeyer](https://studiomeyer.io), AI agency from Mallorca, Spain.
