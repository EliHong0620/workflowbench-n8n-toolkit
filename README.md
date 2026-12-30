# WorkflowBench — 2026 Automation Pricing Benchmarks & Tested n8n Workflows

[![Interactive Calculator](https://img.shields.io/badge/Live_Calculator-blankhz.fun%2Fcalculator-4f46e5?style=flat-square)](https://blankhz.fun/calculator)
[![n8n JSON Auditor](https://img.shields.io/badge/n8n_$env_Auditor-blankhz.fun%2Ftools-0ea5e9?style=flat-square)](https://blankhz.fun/tools/n8n-json-auditor)
[![n8n Tested](https://img.shields.io/badge/Tested_on-n8n_v3.7.6-10b981?style=flat-square)](https://blankhz.fun/templates)
[![License: MIT](https://img.shields.io/badge/License-MIT-slate?style=flat-square)](./LICENSE)

![WorkflowBench 2026 Monthly Cost Snapshot](./assets/og-workflowbench.png)

Comparing workflow automation bills in 2026 is messy because every vendor bills on a different unit: **Tasks** (Zapier, Pabbly), **Credits** (Make, Activepieces, Gumloop, Lindy), **Executions** (n8n Cloud), **CPU-seconds** (Latenode), or flat **VPS infrastructure** (self-hosted n8n / Activepieces).

This MIT-licensed repository publishes:
1. **Machine-readable December 2026 pricing data** across 8 platforms (10 cloud & self-hosted setups) in [`data/pricing-2026-summary.json`](./data/pricing-2026-summary.json) (also hosted live at [`https://blankhz.fun/data/pricing-2026.json`](https://blankhz.fun/data/pricing-2026.json)).
2. **Three free, real-instance-tested n8n v3.7.6 workflows** (all built with native **Bearer Auth**, zero `$env` references, 3× HTTP retries, and safe `.invalid` webhook placeholders so they run cleanly with `N8N_BLOCK_ENV_ACCESS_IN_NODE=true`):
   - **[`FREE-001` (8 nodes): AI Competitor & RSS Daily Digest](./workflows/free-001-ai-competitor-digest-n8n.json)**
   - **[`FREE-002` (10 nodes): Production Webhook & Error Alert AI Triager](./workflows/free-002-webhook-error-triage-n8n.json)**
   - **[`FREE-003` (9 nodes): Payment Webhook Revenue Alert, AI Welcome & CRM Sync](./workflows/free-003-payment-order-alert-crm-n8n.json)**

👉 **5 Free Browser Utilities (100% client-side, zero login):**
- [Interactive 8-Platform Cost Calculator](https://blankhz.fun/calculator) *(1-click Save PNG chart & Copy Markdown Table)*
- [n8n 2.0+ / 3.x `$env` & Security JSON Auditor + Auto-Fixer](https://blankhz.fun/tools/n8n-json-auditor) *(detects blocked `$env`, leaked keys, exposed webhooks & missing retries locally)*
- [Self-Hosted n8n Docker Compose + Caddy HTTPS Generator](https://blankhz.fun/tools/n8n-docker-compose-generator) *(SQLite or PostgreSQL 16 + automatic 14-day backups)*
- [n8n Cron Schedule Builder & Monthly Cost Calculator](https://blankhz.fun/tools/n8n-cron-schedule-builder) *(next 6 UTC run times + pasteable n8n Schedule Trigger JSON)*
- [All-In AI Workflow Cost Calculator (Platform + BYO LLM Tokens)](https://blankhz.fun/tools/llm-api-workflow-cost-calculator) *(editable $/1M wholesale token rates vs credit-bundled AI agents)*

---

## 1. Audited 2026 Monthly Cost Comparison (Annual Billing)

All figures below match [`data/pricing-2026-summary.json`](./data/pricing-2026-summary.json) and the live [WorkflowBench Cost Calculator](https://blankhz.fun/calculator) (excluding direct BYO LLM API token spend on Zapier, Make, n8n, Latenode, Activepieces, and Pabbly).

| Platform / Setup | Billing Unit | 2,500 runs × 6 steps (AI) | 5,000 runs × 8 steps (AI) | Full Audit |
| :--- | :--- | :---: | :---: | :--- |
| **Latenode** | CPU seconds (PAYG) | **$0/mo** *(Free 10K CPU sec)* | **$0.96/mo** *(18K CPU sec)* | [Latenode Pricing](https://blankhz.fun/pricing/latenode) |
| **n8n Self-Hosted** | Flat VPS (Docker) | **~$6/mo** *(2 vCPU / 4 GB)* | **~$6/mo** *(2 vCPU / 4 GB)* | [Self-Hosted n8n Math](https://blankhz.fun/pricing/n8n-self-hosted) |
| **Activepieces Self-Hosted** | Flat VPS (Docker) | **~$6/mo** *(2 vCPU / 4 GB)* | **~$6/mo** *(2 vCPU / 4 GB)* | [Activepieces Pricing](https://blankhz.fun/pricing/activepieces) |
| **Activepieces Cloud** | Credits | **$16/mo** *(Plus 10K)* | **$16/mo** *(Plus 10K)* | [Activepieces Pricing](https://blankhz.fun/pricing/activepieces) |
| **Pabbly Connect** | Tasks | **$16/mo** *(Standard 10K)* | **$69/mo** *(Unlimited Fair Use)* | [Pabbly Pricing](https://blankhz.fun/pricing/pabbly) |
| **n8n Cloud** | Executions | **$20/mo** *(Starter 2.5K)* | **$50/mo** *(Pro 10K)* | [n8n Cloud Pricing](https://blankhz.fun/pricing/n8n) |
| **Make** | Credits (ex-Ops) | **$21/mo** *(Core 20K)* | **$72/mo** *(Core 80K)* | [Make Pricing](https://blankhz.fun/pricing/make) |
| **Zapier** | Tasks | **$129/mo** *(Pro 10K)* | **$289/mo** *(Pro 50K)* | [Zapier Pricing](https://blankhz.fun/pricing/zapier) |
| **Gumloop** | Credits | **$199.50/mo** *(Pro + overage)* | **$537/mo** *(Pro + overage)* | [Gumloop Pricing](https://blankhz.fun/pricing/gumloop) |
| **Lindy AI** | Agent Credits | **$399.98/mo** *(Team 70K)* | **$999.95/mo** *(Team 175K)* | [Lindy Pricing](https://blankhz.fun/pricing/lindy) |

---

## 2. Three Free Tested n8n v3.7.6 Workflows Included in This Repo

### `FREE-001` — AI Competitor & RSS Daily Digest (8 Nodes)
- **File:** [`workflows/free-001-ai-competitor-digest-n8n.json`](./workflows/free-001-ai-competitor-digest-n8n.json) · [Architecture & Setup](https://blankhz.fun/templates/ai-competitor-digest-n8n)
- Monitors competitor RSS feeds every weekday, strips HTML, deduplicates URLs, filters to the last 24h, short-circuits on zero updates, summarizes via OpenAI-compatible Bearer Auth, and posts to Slack/Discord (`/slack`).

![FREE-001 n8n workflow canvas](./assets/free-001-canvas.png)

### `FREE-002` — Production Webhook & Error Alert AI Triager (10 Nodes + Setup Guide)
- **File:** [`workflows/free-002-webhook-error-triage-n8n.json`](./workflows/free-002-webhook-error-triage-n8n.json) · [Architecture & Webhook I/O Contract](https://blankhz.fun/templates/webhook-error-triage-n8n)
- Receives production error alerts (`POST /webhook/incident-alert`), **redacts `sk-` API keys, Bearer tokens, Slack/GitHub tokens, and card digits BEFORE any LLM call**, filters out dev noise (`0` LLM spend), classifies P1/P2/P3 root causes in strict JSON, routes P1 to on-call vs P2/P3 to engineering Slack/Discord, and responds with structured HTTP 200 JSON.

![FREE-002 n8n workflow canvas](./assets/free-002-canvas.png)

### `FREE-003` — Payment Webhook Revenue Alert, AI Welcome & CRM Sync (9 Nodes + Setup Guide)
- **File:** [`workflows/free-003-payment-order-alert-crm-n8n.json`](./workflows/free-003-payment-order-alert-crm-n8n.json) · [Architecture & Webhook I/O Contract](https://blankhz.fun/templates/payment-order-alert-crm-n8n)
- Accepts Stripe, Creem, LemonSqueezy, or Paddle checkout webhooks (`POST /webhook/payment-event`), skips test-mode & `$0` orders with `0` LLM calls, drafts a warm plain-text customer welcome email & buyer segment in strict JSON, posts a Slack/Discord revenue alert, syncs the record to your CRM webhook, and responds HTTP 200 JSON.

![FREE-003 n8n workflow canvas](./assets/free-003-canvas.png)

---

## 3. Practical 2026 Engineering & Migration Guides

All 8 guides on [blankhz.fun/guides](https://blankhz.fun/guides) are free, ad-free, and backed by verified configs:

- [How to Fix n8n 2.0+ / 3.x `$env` Access Blocked Errors](https://blankhz.fun/guides/fix-n8n-env-access-blocked)
- [Production n8n Webhook Checklist (PII Redaction, Retries & Empty-Output Traps)](https://blankhz.fun/guides/n8n-production-webhook-checklist)
- [How to Migrate From Zapier to n8n in 2026 (With Interactive ROI Payback Math)](https://blankhz.fun/guides/migrate-zapier-to-n8n)
- [Self-Hosting n8n on a ~$6 Docker VPS](https://blankhz.fun/guides/self-host-n8n-docker-vps)
- [Make Operations to Credits in 2026](https://blankhz.fun/guides/make-operations-to-credits-2026)
- [How to Migrate From Make.com to n8n (Module Mapping & Break-Even)](https://blankhz.fun/guides/migrate-make-to-n8n-2026)
- [Zapier Task Pricing & Overage Math in 2026](https://blankhz.fun/guides/zapier-task-overage-pricing-2026)
- [Relay.app Post-Shutdown Migration Playbook (2026)](https://blankhz.fun/guides/relay-app-shutdown-migration-playbook)

---

## 4. Full Tested n8n v3.7.6 Catalog

Browse [blankhz.fun/templates](https://blankhz.fun/templates) or our [Creem Storefront](https://www.creem.io/stores/workflowbench):
- **FREE-001 (Free, 8 nodes):** [AI Competitor & RSS Daily Digest](https://blankhz.fun/templates/ai-competitor-digest-n8n) *(in this repo)*
- **FREE-002 (Free, 10 nodes):** [Production Webhook & Error Alert AI Triager](https://blankhz.fun/templates/webhook-error-triage-n8n) *(in this repo)*
- **FREE-003 (Free, 9 nodes):** [Payment Webhook Revenue Alert, AI Welcome & CRM Sync](https://blankhz.fun/templates/payment-order-alert-crm-n8n) *(in this repo)*
- **PRO-001 ($19, 14 nodes):** [AI SEO Research, Brief & Draft Pipeline](https://blankhz.fun/templates/ai-seo-brief-draft-pipeline-n8n)
- **PRO-002 ($15, 11 nodes):** [B2B Lead Enrichment & Personalized Cold Outreach Engine](https://blankhz.fun/templates/lead-enrichment-cold-outreach-n8n)
- **PRO-003 ($29, 12 nodes):** [AI Customer Support Triage, KB Draft & Escalation Router](https://blankhz.fun/templates/ai-support-triage-escalation-n8n)
- **All-Access Bundle ($49, 37 nodes — Save $14):** [All 3 Pro workflows together](https://www.creem.io/stores/workflowbench)

---

## 5. Open JSON API, RSS & AI Index

- **Live JSON API (MIT):** [`https://blankhz.fun/data/pricing-2026.json`](https://blankhz.fun/data/pricing-2026.json)
- **RSS 2.0 Feed:** [`https://blankhz.fun/rss.xml`](https://blankhz.fun/rss.xml)
- **LLM index:** [`https://blankhz.fun/llms.txt`](https://blankhz.fun/llms.txt)

Spotted a vendor pricing update or edge case? Open an issue or PR with the official vendor pricing URL and we will re-audit both this repo and [blankhz.fun](https://blankhz.fun).

---

*Independent project — WorkflowBench is not affiliated with, endorsed by, or sponsored by Zapier, Make, n8n, Activepieces, Latenode, Pabbly, Gumloop, or Lindy. All product names and trademarks belong to their respective owners.*
