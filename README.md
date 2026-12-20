# AI Agent Automation Playbook

![Version](https://img.shields.io/badge/version-2026.1-blue.svg) ![License](https://img.shields.io/badge/license-MIT-green.svg) ![Ecosystem](https://img.shields.io/badge/tools-n8n%20%7C%20Make%20%7C%20Webhooks-purple.svg)

A practical reference guide for building reliable, autonomous AI agents and event-driven automation pipelines. This repository moves beyond basic single-prompt chatbots into structured, multi-step agentic workflows that process inputs, call external APIs, evaluate data schemas, and safely handle edge cases.

Every blueprint in this playbook includes clear data flow diagrams, input/output schemas, and deterministic fallback strategies designed for production deployment on open-source automation platforms like n8n, Make, or custom Node.js/Python microservices.

---

## Table of Contents
- [Architecture Fundamentals](#architecture-fundamentals)
- [Recipe 1: Automated Support Ticket Triaging and Sentiment Routing](#recipe-1-automated-support-ticket-triaging-and-sentiment-routing)
- [Recipe 2: Smart Receipt & Invoice Extractor to Database](#recipe-2-smart-receipt--invoice-extractor-to-database)
- [Recipe 3: Executive Meeting Transcript Summarizer and Task Dispatcher](#recipe-3-executive-meeting-transcript-summarizer-and-task-dispatcher)
- [Recipe 4: Competitive Intelligence Radar and Slack Digest](#recipe-4-competitive-intelligence-radar-and-slack-digest)
- [Recipe 5: Multi-Platform Content Repurposing Engine](#recipe-5-multi-platform-content-repurposing-engine)
- [Error Handling and Guardrails](#error-handling-and-guardrails)
- [How to Use](#how-to-use)
- [Contributing](#contributing)

---

## Architecture Fundamentals

Production AI agents differ from chat completions because they follow a strict loop: Observe, Think, Act, and Verify.

```text
   [Incoming Webhook / Event Trigger]
                   │
                   ▼
      ┌─────────────────────────┐
      │ Schema Validation Node  │
      └────────────┬────────────┘
                   │
                   ▼
      ┌─────────────────────────┐
      │   LLM Structured Output │ ◄── Enforces JSON Schema (Pydantic / Zod)
      └────────────┬────────────┘
                   │
                   ▼
         /─────────────────\
        <  Validation Pass? >
         \─────────────────/
          │ Yes         │ No
          │             └──► [Retry / Fallback Human Review]
          ▼
   [External Action Tool / API Call]
          │
          ▼
   [Database Logging & Confirmation Webhook]
```

---

## Recipe 1: Automated Support Ticket Triaging and Sentiment Routing

### Objective
Automatically categorize incoming customer tickets, detect customer churn risk, enrich the ticket with CRM records, and route urgent cases directly to an on-call escalation channel while drafting a helpful preliminary response for the rest.

### Data Flow
1. **Trigger**: Zendesk or Freshdesk webhook triggers on ticket creation.
2. **Enrichment**: HTTP request fetches customer lifetime value and plan tier from Stripe API.
3. **LLM Evaluation**: Model analyzes customer message against strict JSON schema for urgency (1-5), category (Billing, Bug, Feature, How-To), and churn sentiment.
4. **Branching Router**:
   - *If urgency >= 4 OR churn sentiment is High*: Post alert to internal Slack `#support-critical` with ticket summary and direct customer profile link.
   - *If urgency <= 3*: Generate personalized troubleshooting draft based on company documentation, saving the draft to the ticket without auto-sending.

### Output JSON Schema
```json
{
  "ticket_id": "TK-8942",
  "urgency_score": 5,
  "category": "Billing",
  "churn_risk": true,
  "summary": "User charged twice for annual seat license; subscription locked unexpectedly.",
  "recommended_action": "Refund duplicate charge and reset seat provisioning flag."
}
```

---

## Recipe 2: Smart Receipt & Invoice Extractor to Database

### Objective
Parse incoming financial PDF attachments from an inbox, extract structured vendor and tax data using visual multimodal models, and log entries into an accounting database (PostgreSQL / Google Sheets).

### Data Flow
1. **Trigger**: IMAP Email node monitors `accounting@companymail.io` for attachments ending in `.pdf` or `.png`.
2. **Image Conversion**: PDF pages converted to base64 images.
3. **Extraction**: Multimodal model runs structured extraction to isolate invoice numbers, line items, VAT/sales tax rates, currency codes, and net totals.
4. **Validation**: JavaScript Code node calculates `sum(line_items) == subtotal` to verify math accuracy.
5. **Destination**: Appends validated row to Google Sheets and sends confirmation notification.

---

## Recipe 3: Executive Meeting Transcript Summarizer and Task Dispatcher

### Objective
Ingest raw meeting transcripts from Zoom, Google Meet, or Fireflies, extract high-signal decisions and assigned tasks, and push them directly to project management tools with assigned owners and deadlines.

### Data Flow
1. **Trigger**: Webhook fires upon meeting recording processing.
2. **Transcript Chunking**: Text splits into 12,000-token chunks with 500-token overlaps to prevent context boundary clipping.
3. **Information Extraction**: LLM identifies: Key Decisions, Open Blockers, and Explicit Action Items formatted as `[Owner] [Verb] [Deliverable] [Date]`.
4. **Action Dispatch**: For each extracted task, the workflow creates an issue in Linear or Jira with the speaker set as the task reporter.

---

## Recipe 4: Competitive Intelligence Radar and Slack Digest

### Objective
Monitor competitor documentation, public changelogs, and press releases, generating a concise weekly competitive briefing for product leadership.

### Data Flow
1. **Trigger**: Schedule node executes every Monday at 07:00 UTC.
2. **Scraper**: Headless browser node grabs text from public changelog RSS feeds and documentation update pages.
3. **Differential Check**: Compares current page hash against previously stored Supabase record to identify genuine changes.
4. **Synthesis**: LLM analyzes newly released competitor features, scoring potential impact on our product roadmap.
5. **Delivery**: Sends Markdown digest to `#market-intelligence` Slack channel.

---

## Recipe 5: Multi-Platform Content Repurposing Engine

### Objective
Take one long-form markdown technical article and automatically synthesize an executive summary for LinkedIn, a technical breakdown thread for Mastodon, and an email newsletter excerpt.

### Data Flow
1. **Trigger**: GitHub webhook on merged pull request in `/articles` folder.
2. **Deconstruction**: Script parses title, subtitles, code snippets, and conclusion.
3. **Parallel LLM Generation**:
   - *Worker A*: Creates 150-word corporate insight post with bullet points for LinkedIn.
   - *Worker B*: Formats 5-part sequential technical post thread preserving code formatting.
   - *Worker C*: Drafts email newsletter subject line options with open-rate optimization notes.
4. **Storage**: Commits output files directly to `/distribution` branch for editorial sign-off.

---

## Error Handling and Guardrails

Production agents must never break silently. Implement these three core failure rules:

1. **Strict JSON Schema Enforcement**: Never accept raw unstructured text from an LLM. Always require valid JSON with complete type verification.
2. **Self-Healing Loop**: If the LLM generates unparseable JSON, pipe the error trace back to the model with an automated prompt: `The previous response failed validation with error: [Error]. Fix the syntax and return valid JSON only.`
3. **Deterministic Financial Caps**: Always cap automated batch iterations. Limit maximum web scraping pages and loop executions to prevent runaway API billing.

---

## How to Use
1. Install an automation platform such as [n8n](https://n8n.io) (self-hosted or cloud) or Make.
2. Import the sample blueprint workflow from `blueprints/ticket-triage-workflow.json`.
3. Configure your API credentials for OpenAI, Anthropic, or local Ollama instances.
4. Set up webhook URLs in your source applications (Zendesk, GitHub, or Stripe).
5. Test with sample test payloads provided in `blueprints/sample-payloads.json` before activating.

---

## Contributing
We welcome new workflow architectures, bug fixes in blueprint JSON files, and integrations with emerging developer tools. Please review the style guide in `CONTRIBUTING.md` before opening a pull request.