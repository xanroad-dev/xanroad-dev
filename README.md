# Hi, I'm an n8n & AI Automation Engineer

I build **n8n workflows, AI agents, and custom API integrations** for e-commerce and SaaS teams that want to stop doing repetitive ops work by hand.

Most automations break on the first weird payload or edge case, so I focus on the details that keep them running:
- **Guardrails & Reliability:** Confidence thresholds, strict JSON schema checks, retry logic, and shared `Error Trigger` handlers.
- **Human-in-the-Loop:** Approval gates in Telegram or Slack before anything customer-facing or irreversible fires.
- **Clean Architecture:** Descriptive node names, color-coded sticky notes, zero hardcoded credentials, and clear setup docs.

### Core Tech Stack
- **Automation:** n8n (self-hosted Docker & Cloud), Webhooks, REST APIs (OAuth2 / Bearer)
- **AI / LLMs:** OpenAI, Gemini, Claude, Structured Outputs, RAG, AI Agents
- **Data & Code:** JavaScript (n8n Code nodes), SQL, PostgreSQL (Supabase), Google Sheets, JSON
- **Integrations:** Gmail, Telegram Bot API, HubSpot, Slack, Shopify

### Featured Workflows
- **[`n8n-ai-support-triage`](https://github.com/xanroad-dev/n8n-ai-support-triage)** — Support email triage & routing engine with OpenAI structured outputs, a `0.80` confidence gate, Telegram approval before sending Gmail replies, and a shared error-logging workflow.
- **[`n8n-lead-qualification-crm`](https://github.com/xanroad-dev/n8n-lead-qualification-crm)** — Inbound B2B lead qualification pipeline using Google Gemini structured scoring, SSRF-safe homepage enrichment, HubSpot contact upsert & deal routing, Slack Block Kit alerts, and a Slack error handler.
- **[`n8n-invoice-extraction-supabase`](https://github.com/xanroad-dev/n8n-invoice-extraction-supabase)** — PDF & text invoice extraction pipeline with Gemini (`temp=0`), deterministic JS math reconciliation (`sum(items) + tax == total`), atomic PostgreSQL/Supabase CTE inserts with partial-index deduplication, and Slack exception alerts.
- **[`n8n-shopify-order-ops`](https://github.com/xanroad-dev/n8n-shopify-order-ops)** — Shopify `orders/create` handler with raw-body `HMAC-SHA256` verification, fast `200`/`401` SLA responses, idempotent Supabase storage, fraud-risk & VIP routing, Gemini ops briefs, and Slack Block Kit cards.
