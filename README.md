<p align="center">
  <a href="https://getfusedrop.com">
    <img src="https://getfusedrop.com/og-cover.png" alt="GetFuseDrop — 1-Click AI Automation Blueprints for n8n & Make.com" width="840" />
  </a>
</p>

<p align="center">
  <a href="https://getfusedrop.com/#free-bundle"><img src="https://img.shields.io/badge/Download_All_7_in_1_ZIP-getfusedrop.com-FF4D1A?style=for-the-badge" alt="Download 7-JSON ZIP" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-0E0F12?style=for-the-badge" alt="MIT License" /></a>
  <img src="https://img.shields.io/badge/v1.1-Deterministic_Guardrails-10B981?style=for-the-badge" alt="v1.1 Guardrails" />
  <img src="https://img.shields.io/badge/n8n-4_Workflows-EA4B71?style=for-the-badge" alt="n8n Workflows" />
  <img src="https://img.shields.io/badge/Make.com-3_Scenarios-6D28D9?style=for-the-badge" alt="Make.com Scenarios" />
</p>

# GetFuseDrop — Free Production AI Automation Blueprints (n8n & Make.com)

Ready-to-import `.json` AI automation workflows for **n8n** and **Make.com** with built-in **Sticky Notes**, safe `JSON.stringify` escaping, and **deterministic JavaScript guardrails** (so AI hallucinations never silently pollute your spreadsheets, CRM, or Slack).

Every workflow in this repo is **MIT-licensed, free to download, and runs on Google Gemini 2.5 Flash's free API tier** — drop the file in, connect your credentials, and ship in under 5 minutes.

> **Prefer 1-click download?** Grab all 7 free JSON files bundled in a single ZIP + visual node graphs & setup checklists at [**getfusedrop.com/#free-bundle**](https://getfusedrop.com/#free-bundle).

---

## What's New in `v1.1.0` — Deterministic Production Guardrails
Schema-validated JSON only guarantees *structure*, not *accuracy*. In `v1.1.0`, our core n8n blueprints now include deterministic JavaScript verification & branching:
- **`#01` Invoice Extractor v1.1:** Verifies `subtotal + tax - discount === total` (`±0.02`), reconciles `line_items`, cross-checks the total verbatim against email text (catching PDF-only/hallucinated numbers), and routes mismatches or `>= $500` bills to `Review_Queue` + Slack Human Approval instead of auto-filing.
- **`#03` Lead Qualifier v1.1:** Blocks spam/honeypot/malformed webhooks *before* calling Gemini, applies deterministic B2B domain vs consumer free-mail scoring, and splits `HOT (>= 75)` Slack alerts from `WARM/COLD` Sheets nurture.
- **`#04` Industry News Radar v1.1:** Merges multiple RSS feeds in parallel, strips UTM tracking params to deduplicate URLs, filters out stale (>48h) & hiring noise, and guards against empty RSS outages.

```mermaid
flowchart LR
  A[Gmail Invoice Trigger] --> B[Gemini 2.5 Flash Parser]
  B --> C[Verify Math & 5 Guardrails JS]
  C --> D{Needs Human Review?}
  D -- Yes: Mismatch / PDF / >=$500 --> E[Review_Queue Sheet + Slack Approval]
  D -- No: Verified Auto --> F[Clean Invoices Ledger + Slack Summary]
```

---

## n8n Workflows (`n8n/`)

| ID | Workflow | What It Does | Setup | JSON File | Visual Guide |
|---|---|---|---|---|---|
| **#01** | **AI Gmail Invoice Extractor `v1.1`** | Extracts Gmail invoice fields with Gemini 2.5 Flash, verifies `subtotal + tax = total` & source text in JS, and routes mismatches or `>= $500` bills to Slack human review | ~4 min | [`n8n/01-gmail-invoice-tracker-n8n.json`](n8n/01-gmail-invoice-tracker-n8n.json) | [Live Preview](https://getfusedrop.com/blueprint/01-gmail-invoice-extractor-sheets-slack/) |
| **#03** | **AI Lead Qualifier & CRM Router `v1.1`** | Pre-AI spam & honeypot gate, deterministic B2B domain scoring (`1–100`), ActiveCampaign CRM sync, and split routing for HOT Slack pings vs WARM/COLD nurture | ~6 min | [`n8n/03-ai-lead-qualifier-crm-n8n.json`](n8n/03-ai-lead-qualifier-crm-n8n.json) | [Live Preview](https://getfusedrop.com/blueprint/03-ai-lead-qualifier-activecampaign-crm/) |
| **#04** | **Multi-Source Industry News Radar `v1.1`** | Merges Hacker News + TechCrunch AI RSS at 6 AM, deduplicates URLs, guards empty feeds, and delivers a structured executive brief to Notion + Slack | ~5 min | [`n8n/04-daily-industry-news-brief-n8n.json`](n8n/04-daily-industry-news-brief-n8n.json) | [Live Preview](https://getfusedrop.com/blueprint/04-daily-niche-news-radar-notion-kit/) |
| **#06** | **Meeting Transcript → Notion Tasks** | Parses raw call transcripts into owners, priorities, and deadlines, logs tasks in Notion, and auto-books focus blocks in Reclaim.ai | ~5 min | [`n8n/06-meeting-notes-to-tasks-n8n.json`](n8n/06-meeting-notes-to-tasks-n8n.json) | [Live Preview](https://getfusedrop.com/blueprint/06-meeting-transcript-notion-reclaim-tasks/) |

## Make.com Scenarios (`make/`)

| ID | Scenario | What It Does | Setup | JSON File | Visual Guide |
|---|---|---|---|---|---|
| **#02** | **1 Video → 7 Social Posts Engine** | Watches a YouTube RSS feed and generates a LinkedIn post, an X thread, and a Kit newsletter draft automatically | ~5 min | [`make/02-youtube-to-linkedin-x-make.json`](make/02-youtube-to-linkedin-x-make.json) | [Live Preview](https://getfusedrop.com/blueprint/02-youtube-to-linkedin-x-newsletter/) |
| **#05** | **Blog-to-Audio Podcast Generator** | Converts any article URL into a narrated AI audio summary via ElevenLabs + ready-to-post social caption | ~6 min | [`make/05-ai-voice-podcast-clips-make.json`](make/05-ai-voice-podcast-clips-make.json) | [Live Preview](https://getfusedrop.com/blueprint/05-article-to-ai-podcast-elevenlabs/) |
| **#07** | **E-Commerce Review Responder** | Classifies incoming reviews by sentiment, auto-drafts empathetic responses for 1–3 star reviews (escalating to Slack), and logs 5-star testimonials | ~5 min | [`make/07-ecommerce-review-responder-make.json`](make/07-ecommerce-review-responder-make.json) | [Live Preview](https://getfusedrop.com/blueprint/07-ecommerce-review-responder-sentiment/) |

---

## Need the 8 Pro Revenue & Ops Workflows + 25 AI Prompts?
If these 7 free blueprints save you hours, you can support the project and grab the full **GetFuseDrop Pro Vault ($19 one-time, commercial client license, lifetime updates)** — including Competitor Price Spy (`#08`), AI Cold Outreach Personalizer (`#09`), Support Triage (`#10`), Stripe Failed-Payment Churn Defender (`#11`), Ad Creative Factory (`#12`), Viral Hook Harvester (`#13`), Zero-Touch Client Onboarding (`#14`), and Friday AI CFO Digest (`#15`):

- **Inspect all 15 blueprints:** [getfusedrop.com/#vault](https://getfusedrop.com/#vault)
- **Instant ZIP on Gumroad:** [getfusedrop.gumroad.com/l/getfusedrop-vault](https://getfusedrop.gumroad.com/l/getfusedrop-vault)

---

## Quick Import Instructions

### Importing into n8n (Cloud or Self-Hosted VPS)
1. Open your n8n instance and create a **New Workflow**.
2. Click the top-right `...` menu → **Import from File...** and select any `.json` file from `n8n/`.
3. Follow the built-in Sticky Notes inside the canvas, add your free Gemini API key from [Google AI Studio](https://aistudio.google.com/apikey), and toggle **Active**.

### Importing into Make.com
1. Create a free [Make.com](https://www.make.com/en/register?pc=nodedrop) account (1,000 ops/mo free) and open a **New Scenario**.
2. Click the bottom toolbar `...` (**More**) → **Import Blueprint** and upload any `.json` file from `make/`.
3. Connect your OAuth accounts / API keys, click **Run once**, and enable scheduling.

---

## Follow & Tutorials
- **Website & Free 7-JSON ZIP Bundle:** [getfusedrop.com](https://getfusedrop.com)
- **Engineering Deep-Dives:** [dev.to/getfusedrop](https://dev.to/getfusedrop)
- **Short Video Walkthroughs:** [YouTube](https://www.youtube.com/@getfusedrop) · [TikTok](https://www.tiktok.com/@getfusedrop) · [Instagram](https://www.instagram.com/getfusedrop/)

## Independence & As-Is Notice

This repository is an independent collection of JSON automation templates for n8n and Make.com and is not affiliated with, sponsored by, or connected to n8n GmbH, Make.com, or any third-party workflow engine. All workflows are provided **"as-is"** without warranty — always test with sample data and keep human review on financial or customer-facing outputs.

## License

MIT License — free to modify and deploy for personal or client projects. See [`LICENSE`](LICENSE).
