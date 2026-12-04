<p align="center">
  <a href="https://getnodedrop.com">
    <img src="https://getnodedrop.com/og-cover.png" alt="NodeDrop — 1-Click AI Automation Blueprints for n8n & Make.com" width="840" />
  </a>
</p>

<p align="center">
  <a href="https://getnodedrop.com"><img src="https://img.shields.io/badge/Live_Directory-getnodedrop.com-FF4D1A?style=for-the-badge" alt="Live Directory" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-0E0F12?style=for-the-badge" alt="MIT License" /></a>
  <img src="https://img.shields.io/badge/n8n-4_Workflows-EA4B71?style=for-the-badge" alt="n8n Workflows" />
  <img src="https://img.shields.io/badge/Make.com-3_Scenarios-6D28D9?style=for-the-badge" alt="Make.com Scenarios" />
  <img src="https://img.shields.io/badge/AI-Gemini_2.5_Flash_Free_Tier-10B981?style=for-the-badge" alt="Gemini 2.5 Flash" />
</p>

# NodeDrop — Free Production AI Automation Blueprints (n8n & Make.com)

Ready-to-import `.json` AI automation workflows for **n8n** and **Make.com** with built-in n8n **Sticky Notes** and safe JSON escaping. Every workflow in this repo is **MIT-licensed, free to download, and requires zero signup** — drop the file in, connect your credentials (works on Google Gemini 2.5 Flash's free API tier), and ship in under 5 minutes.

> **Interactive visual node graphs, search (`/`), and 5-minute checklists:** [**getnodedrop.com**](https://getnodedrop.com)

---

## Example Architecture (`#01 AI Gmail Invoice Extractor`)

```mermaid
flowchart LR
  A[Gmail Invoice Trigger] --> B[Gemini 2.5 Flash JSON Parser]
  B --> C[Normalize Invoice JSON]
  C --> D[Append to Google Sheets]
  C --> E[Slack #finance Alert]
```

---

## n8n Workflows (`n8n/`)

| ID | Workflow | What It Does | Setup | JSON File | Visual Guide |
|---|---|---|---|---|---|
| **#01** | **AI Gmail Invoice Extractor** | Watches Gmail for incoming invoices/receipts, extracts vendor + invoice # + total via Gemini 2.5 Flash, logs a clean row to Google Sheets, and pings Slack | ~4 min | [`n8n/01-gmail-invoice-tracker-n8n.json`](n8n/01-gmail-invoice-tracker-n8n.json) | [Live Preview](https://getnodedrop.com/blueprint/01-gmail-invoice-extractor-sheets-slack/) |
| **#03** | **AI Lead Qualifier & CRM Router** | Scores inbound webhook leads 1–100 with AI, syncs contacts to CRM, and alerts Slack with a drafted reply for hot leads | ~6 min | [`n8n/03-ai-lead-qualifier-crm-n8n.json`](n8n/03-ai-lead-qualifier-crm-n8n.json) | [Live Preview](https://getnodedrop.com/blueprint/03-ai-lead-qualifier-activecampaign-crm/) |
| **#04** | **Daily Niche News Radar** | Pulls RSS feeds every weekday at 6 AM, picks top 5 stories with Gemini AI, and writes an executive brief to Notion | ~5 min | [`n8n/04-daily-industry-news-brief-n8n.json`](n8n/04-daily-industry-news-brief-n8n.json) | [Live Preview](https://getnodedrop.com/blueprint/04-daily-niche-news-radar-notion-kit/) |
| **#06** | **Meeting Transcript → Notion Tasks** | Parses raw call transcripts into owners, priorities, and deadlines, logs tasks in Notion, and auto-books focus blocks in Reclaim.ai | ~5 min | [`n8n/06-meeting-notes-to-tasks-n8n.json`](n8n/06-meeting-notes-to-tasks-n8n.json) | [Live Preview](https://getnodedrop.com/blueprint/06-meeting-transcript-notion-reclaim-tasks/) |

## Make.com Scenarios (`make/`)

| ID | Scenario | What It Does | Setup | JSON File | Visual Guide |
|---|---|---|---|---|---|
| **#02** | **1 Video → 7 Social Posts Engine** | Watches a YouTube RSS feed and generates a LinkedIn post, an X thread, and a Kit newsletter draft automatically | ~5 min | [`make/02-youtube-to-linkedin-x-make.json`](make/02-youtube-to-linkedin-x-make.json) | [Live Preview](https://getnodedrop.com/blueprint/02-youtube-to-linkedin-x-newsletter/) |
| **#05** | **Blog-to-Audio Podcast Generator** | Converts any article URL into a narrated AI audio summary via ElevenLabs + ready-to-post social caption | ~6 min | [`make/05-ai-voice-podcast-clips-make.json`](make/05-ai-voice-podcast-clips-make.json) | [Live Preview](https://getnodedrop.com/blueprint/05-article-to-ai-podcast-elevenlabs/) |
| **#07** | **E-Commerce Review Responder** | Classifies incoming reviews by sentiment, auto-drafts empathetic responses for 1–3 star reviews (escalating to Slack), and logs 5-star testimonials | ~5 min | [`make/07-ecommerce-review-responder-make.json`](make/07-ecommerce-review-responder-make.json) | [Live Preview](https://getnodedrop.com/blueprint/07-ecommerce-review-responder-sentiment/) |

---

## Quick Import Instructions

### Importing into n8n (Cloud or Self-Hosted VPS)
1. Open your n8n instance and create a **New Workflow**.
2. Click the top-right `...` menu → **Import from File...** and select any `.json` file from `n8n/`.
3. Follow the built-in Sticky Notes inside the canvas, add your free Gemini API key from [Google AI Studio](https://aistudio.google.com/apikey), and toggle **Active**.

### Importing into Make.com
1. Create a **New Scenario** in Make.com.
2. Click the bottom toolbar `...` (**More**) → **Import Blueprint** and upload any `.json` file from `make/`.
3. Connect your OAuth accounts / API keys, click **Run once**, and enable scheduling.

---

## Follow & Tutorials
- **Website & Interactive Blueprints:** [getnodedrop.com](https://getnodedrop.com)
- **Step-by-Step Technical Articles:** [dev.to/nodedrop](https://dev.to/nodedrop)
- **Short Video Walkthroughs:** [YouTube](https://www.youtube.com/@getnodedrop) · [TikTok](https://www.tiktok.com/@getnodedrop) · [Instagram](https://www.instagram.com/nodedrop/)

## License

MIT License — free to modify and deploy for personal or client projects. See [`LICENSE`](LICENSE).
