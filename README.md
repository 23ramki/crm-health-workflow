# CRM Pipeline Health AI Agent

An automated AI agent that pulls live deal data from HubSpot, runs each deal through Gemini 2.5 Flash for a one-sentence health analysis, aggregates the results, and fires a formatted report to Slack — on a schedule or on-demand via webhook.

Built as a portfolio project to demonstrate a production-grade AI automation pipeline using tools that actually matter in B2B SaaS environments.

---

## What it does

Every run, the agent:

1. Fetches all open deals from HubSpot CRM (name, stage, amount, close date, description)
2. Sends each deal individually to Gemini 2.5 Flash with a targeted prompt
3. Gets back a one-sentence health verdict per deal (at-risk flags, stall signals, win probability)
4. Aggregates all analyses into a single report
5. Posts the report to a Slack channel (`#pipeline-health`)

The result: a sales team wakes up to an AI-generated CRM digest with zero manual effort.

---

## Stack

| Layer | Tool |
|---|---|
| CRM | HubSpot (Private App token auth) |
| AI | Gemini 2.5 Flash via REST API |
| Automation | n8n (self-hosted) |
| Notifications | Slack Incoming Webhook |

---

## Workflow

Two trigger variants are included:

- **Schedule Trigger** (`crm-health-workflow.json`) — runs automatically on a set interval
- **Webhook Trigger** (`crm-health-workflow-webhook.json`) — fires on-demand via HTTP POST, useful for CI/CD hooks or manual refreshes

Both workflows share the same core pipeline:

```
[Trigger] → Fetch HubSpot Deals → Process Pipeline Data → Gemini Health Analysis → Aggregate Analyses → Send Slack Alert
```

---

## Setup

### Prerequisites

- n8n instance (self-hosted or cloud)
- HubSpot account with a Private App token
- Google AI Studio API key (Gemini)
- Slack workspace with an Incoming Webhook configured

### Steps

1. Clone this repo
2. Import the workflow JSON into n8n (`Settings → Import Workflow`)
3. Replace the three credential placeholders in the workflow nodes:
   - `YOUR_HUBSPOT_TOKEN` → your HubSpot Private App token (`pat-na1-...`)
   - `YOUR_GEMINI_API_KEY` → your Google AI Studio key
   - `YOUR_SLACK_WEBHOOK_URL` → your Slack Incoming Webhook URL
4. Activate the workflow

---

## Sample output

The Slack report looks like this:

> **CRM Pipeline Health Report**
>
> 1. The NovaTech Industries Starter Pack deal, valued at $18,500 and closed in just three weeks due to a Q1 deadline, shows strong potential for future expansion...
>
> 2. This $67,000 Pinnacle Systems deal, currently in the "presentation scheduled" stage, is poised for success due to a clearly identified pain point with manual reporting...
>
> 8. Dalton & Co - Pro Suite, a $38,000 deal stuck in 'Qualified to Buy' for over 7 weeks with an expired close date and unresponsive primary contact, requires immediate re-engagement or disqualification.

The AI correctly flagged all 4 intentionally stale/at-risk deals in the sample dataset.

---

## Sample data

`hubspot_sample_deals.csv` contains 15 synthetic B2B SaaS deals covering a realistic mix of stages and health states — including 4 intentionally unhealthy deals (past close date, still open, no recent activity) to validate the AI's pattern recognition.

---

## Why HubSpot + n8n

- HubSpot's Private App auth is a plain Bearer token — no OAuth redirect dance, no callback URL setup, works immediately in self-hosted environments
- n8n's visual workflow editor makes the data flow auditable without reading code
- Gemini 2.5 Flash hits the sweet spot of speed and intelligence for single-sentence deal analysis at scale

---

## Author

Adithya Ramakrishnan · [adithyaramakrishnan2309@gmail.com](mailto:adithyaramakrishnan2309@gmail.com)
