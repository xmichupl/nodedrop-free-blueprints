# NodeDrop — Free Production AI Automation Blueprints (n8n & Make.com)

Ready-to-import `.json` AI automation workflows for **n8n** and **Make.com**. Every workflow below is **MIT-licensed, free to download, and requires no signup** — import the JSON, connect your credentials (works on Google Gemini 2.5 Flash's free API tier), and ship in under 5 minutes.

> **Interactive visual node graphs & search:** [getnodedrop.pages.dev](https://getnodedrop.pages.dev)

---

## n8n Workflows (`n8n/`)

| ID | Workflow | What It Does | Setup | JSON File |
|---|---|---|---|---|
| **#01** | **AI Gmail Invoice Extractor** | Watches Gmail for incoming invoices/receipts, extracts vendor + invoice # + total via Gemini 2.5 Flash, logs a clean row to Google Sheets, and pings Slack | ~4 min | [`n8n/01-gmail-invoice-tracker-n8n.json`](n8n/01-gmail-invoice-tracker-n8n.json) |
| **#03** | **AI Lead Qualifier & CRM Router** | Scores inbound webhook leads with AI, routes qualified leads to Slack + CRM, and drafts a tailored first response | ~6 min | [`n8n/03-ai-lead-qualifier-crm-n8n.json`](n8n/03-ai-lead-qualifier-crm-n8n.json) |
| **#04** | **Daily Niche News Radar** | Pulls RSS feeds each morning, deduplicates and summarizes the top stories with Gemini AI, and delivers a structured brief | ~5 min | [`n8n/04-daily-industry-news-brief-n8n.json`](n8n/04-daily-industry-news-brief-n8n.json) |
| **#06** | **Meeting Transcript → Notion Tasks** | Parses raw call transcripts into structured owners, priorities, and deadlines, then creates action items directly in Notion | ~5 min | [`n8n/06-meeting-notes-to-tasks-n8n.json`](n8n/06-meeting-notes-to-tasks-n8n.json) |

## Make.com Scenarios (`make/`)

| ID | Scenario | What It Does | Setup | JSON File |
|---|---|---|---|---|
| **#02** | **1 Video → 7 Social Posts Engine** | Watches a YouTube RSS feed and generates a LinkedIn post, an X thread, and a Kit newsletter draft automatically | ~5 min | [`make/02-youtube-to-linkedin-x-make.json`](make/02-youtube-to-linkedin-x-make.json) |
| **#05** | **Blog-to-Audio Podcast Generator** | Converts any article URL into a narrated AI audio summary via ElevenLabs + ready-to-post social caption | ~6 min | [`make/05-ai-voice-podcast-clips-make.json`](make/05-ai-voice-podcast-clips-make.json) |
| **#07** | **E-Commerce Review Responder** | Classifies incoming reviews by sentiment, auto-drafts empathetic responses for 1–3 star reviews (escalating to Slack), and logs 5-star testimonials | ~5 min | [`make/07-ecommerce-review-responder-make.json`](make/07-ecommerce-review-responder-make.json) |

---

## Quick Import Instructions

### Importing into n8n
1. Open your n8n instance (self-hosted or n8n Cloud) and create a **New Workflow**.
2. Click the top-right `...` menu → **Import from File...** and select any `.json` file from `n8n/`.
3. Replace placeholder IDs (`YOUR_SPREADSHEET_ID`, etc.) and attach your credentials (free Gemini API key from [Google AI Studio](https://aistudio.google.com/apikey)).
4. Test once and toggle **Active**.

### Importing into Make.com
1. Create a **New Scenario** in Make.com.
2. Click the bottom toolbar `...` (**More**) → **Import Blueprint** and upload any `.json` file from `make/`.
3. Click each module to connect OAuth accounts / API keys.
4. Click **Run once** to verify, then enable scheduling.

---

## License

MIT License — free to modify and deploy for personal or client projects. See [`LICENSE`](LICENSE).
