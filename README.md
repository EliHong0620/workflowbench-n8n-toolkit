# WorkflowBench — 2026 Automation Pricing Benchmarks & Tested n8n Workflow

[![Interactive Calculator](https://img.shields.io/badge/Live_Calculator-blankhz.fun%2Fcalculator-4f46e5?style=flat-square)](https://blankhz.fun/calculator)
[![n8n Tested](https://img.shields.io/badge/Tested_on-n8n_v3.7.6-10b981?style=flat-square)](https://blankhz.fun/templates/ai-competitor-digest-n8n)
[![License: MIT](https://img.shields.io/badge/License-MIT-slate?style=flat-square)](./LICENSE)

![WorkflowBench 2026 Monthly Cost Snapshot](./assets/og-workflowbench.png)

Comparing workflow automation bills in 2026 is messy because every vendor bills on a different unit: **Tasks** (Zapier, Pabbly), **Credits** (Make, Activepieces, Gumloop, Lindy), **Executions** (n8n Cloud), **CPU-seconds** (Latenode), or flat **VPS infrastructure** (self-hosted n8n / Activepieces).

This repository publishes:
1. **Machine-readable December 2026 pricing data** across 8 platforms (10 cloud & self-hosted setups) in [`data/pricing-2026-summary.json`](./data/pricing-2026-summary.json).
2. **A free, import-ready 8-node n8n v3.7.6 workflow** ([`workflows/free-001-ai-competitor-digest-n8n.json`](./workflows/free-001-ai-competitor-digest-n8n.json)) that uses native Bearer Auth and works with `N8N_BLOCK_ENV_ACCESS_IN_NODE=true` (n8n 2.0+ default).

👉 **Interactive calculator (no login required):** [https://blankhz.fun/calculator](https://blankhz.fun/calculator)

---

## 1. Audited 2026 Monthly Cost Comparison (Annual Billing)

All figures below match our audited December 2026 pricing dataset and live [WorkflowBench Cost Calculator](https://blankhz.fun/calculator) (excluding direct BYO LLM API token spend on Zapier, Make, n8n, Latenode, Activepieces, and Pabbly).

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

### Popular Head-to-Head Guides
- [Zapier vs Make (2026)](https://blankhz.fun/compare/zapier-vs-make)
- [Zapier vs n8n (2026)](https://blankhz.fun/compare/zapier-vs-n8n)
- [n8n Cloud vs Self-Hosted (2026)](https://blankhz.fun/compare/n8n-cloud-vs-self-hosted)
- [Latenode vs Pabbly Connect (2026)](https://blankhz.fun/compare/latenode-vs-pabbly)
- [Best Relay.app Alternatives (Post-Shutdown Migration)](https://blankhz.fun/alternatives/relay)

---

## 2. Free Tested n8n Workflow (`FREE-001` — 8 Nodes)

**File:** [`workflows/free-001-ai-competitor-digest-n8n.json`](./workflows/free-001-ai-competitor-digest-n8n.json)

Monitors competitor RSS feeds / changelogs every weekday, strips HTML, deduplicates URLs, filters to the last 24 hours, short-circuits quietly when zero new posts exist (saving LLM tokens), summarizes product & pricing shifts with any OpenAI-compatible API, and sends a digest to Slack (or Discord via `/slack`).

![FREE-001 n8n workflow canvas](./assets/free-001-canvas.png)

### Key Technical Details
- **Tested on:** n8n v3.7.6 with `N8N_BLOCK_ENV_ACCESS_IN_NODE=true`
- **No `$env` dependency:** Uses a standard n8n **Bearer Auth** credential (paste your API key once)
- **Safe placeholders:** Outbound webhook defaults to `https://replace-me.invalid/...` so accidental test runs never leak data
- **Retries included:** 3× automatic retry on RSS fetches and LLM API requests

### Quick Import Steps (2 Minutes)
1. Download [`workflows/free-001-ai-competitor-digest-n8n.json`](./workflows/free-001-ai-competitor-digest-n8n.json).
2. In n8n, open a new workflow → top-right menu (`...`) → **Import from File**.
3. Create a **Bearer Auth** credential with your OpenAI-compatible API key and select it on `Summarize with OpenAI API`.
4. (Optional) Change the API URL or `model` field in `Summarize with OpenAI API` if you use OpenRouter, Gemini OpenAI-compat, or another provider.
5. Replace the `https://replace-me.invalid/...` webhook URL on `Post to Slack / Webhook` with your Slack Incoming Webhook (or Discord webhook with `/slack` appended).
6. Edit the RSS feed array in `Configure Competitor Feeds` and click **Test Workflow**.

---

## 3. More Tested n8n Workflows

If you want ready-to-import, multi-stage n8n v3.7.6 workflows (each with an in-canvas Setup Guide, sample `curl` test command, Bearer Auth, and zero `$env` reliance), see the full catalog at [https://blankhz.fun/templates](https://blankhz.fun/templates):

- **FREE-001 (Free, 8 nodes):** AI Competitor & RSS Daily Digest *(included in this repo)*
- **PRO-001 ($19, 14 nodes):** [AI SEO Research, Brief & Draft Pipeline](https://blankhz.fun/templates/ai-seo-brief-draft-pipeline-n8n)
- **PRO-002 ($15, 11 nodes):** [B2B Lead Enrichment & Personalized Cold Outreach Engine](https://blankhz.fun/templates/lead-enrichment-cold-outreach-n8n)
- **PRO-003 ($29, 12 nodes):** [AI Customer Support Triage, KB Draft & Escalation Router](https://blankhz.fun/templates/ai-support-triage-escalation-n8n)
- **All-Access Bundle ($49, 37 nodes):** All 3 Pro workflows together

---

## 4. Contributing & Corrections

Spotted a vendor pricing change or edge case in [`data/pricing-2026-summary.json`](./data/pricing-2026-summary.json)? Open an issue or pull request with the official vendor pricing URL and we will re-audit and update both this repo and [blankhz.fun](https://blankhz.fun).

---

*Independent project — WorkflowBench is not affiliated with, endorsed by, or sponsored by Zapier, Make, n8n, Activepieces, Latenode, Pabbly, Gumloop, or Lindy. All product names and trademarks belong to their respective owners.*
