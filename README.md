# MailLens ✉

> AI-powered Gmail inbox view. Action items first. Everything else summarised.

![MailLens](icons/icon128.png)

## What it does

MailLens overlays your Gmail inbox with an AI-powered panel that:

1. **Identifies action items** — emails requiring a response, decision, or follow-up, ranked by priority (High/Medium/Low)
2. **Summarises everything else** — one line per non-actionable email so you can scan quickly
3. **Runs inside Gmail** — no new tabs, no new apps, no new subscriptions

Powered by Google Gemini. Free to use with your own API key.

---

## Quick Start

### 1. Get a Gemini API Key (free)
Go to [Google AI Studio](https://aistudio.google.com/apikey) and create an API key. It's free for personal use.

### 2. Install the extension

**Option A: Load unpacked (for now)**
1. Download or clone this repo
2. Open Chrome → `chrome://extensions`
3. Enable **Developer mode** (top right toggle)
4. Click **Load unpacked** → select the `maillens` folder
5. The MailLens icon will appear in your Chrome toolbar

**Option B: Chrome Web Store** *(coming soon)*

### 3. Configure
1. Click the MailLens icon in your toolbar
2. Paste your Gemini API key
3. Enter your name (used for team tagging)
4. Click **Save & Activate**

### 4. Use it
1. Open [Gmail](https://mail.google.com)
2. Click **MailLens** button in the Gmail toolbar, or use the popup
3. The panel slides in with your action items and inbox summary

---

## For Teams

Each team member installs the extension and uses their own Gemini API key (free tier covers daily use easily).

The consistent format means everyone gets the same clean view of their inbox.

### Notion Integration
Combine with the MailLens daily briefing workflow:
- Use Gemini in Gmail to send a formatted daily briefing to your Notion inbox email
- Notion AI agent extracts action items into your task database with "Proposed" status
- See the [Notion setup guide](docs/notion-setup.md) *(coming soon)*

---

## Settings

| Setting | Description |
|---------|-------------|
| Gemini API Key | Your personal API key from Google AI Studio |
| Your Name | Used to tag items in shared Notion databases |
| Auto-analyse on open | Automatically run when Gmail loads |
| Side panel position | Left or right side of Gmail |

---

## How it works

1. When triggered, reads your Gmail inbox (up to 50 emails)
2. Sends email metadata (sender, subject, snippet) to Gemini
3. Gemini classifies each email and returns structured output
4. MailLens renders the panel inside Gmail

**Privacy:** Email content is sent to Google's Gemini API using your own API key. No data passes through any MailLens servers — there are none. This is entirely client-side.

---

## Contributing

This is open source and we welcome contributions.

```
git clone https://github.com/livepeer/maillens
cd maillens
# Load unpacked in Chrome and start hacking
```

**Good first issues:**
- [ ] Add "copy to clipboard" button for action items
- [ ] Support keyboard shortcut to open/close panel
- [ ] Add Notion direct push integration
- [ ] Support multiple AI providers (Claude, GPT-4)
- [ ] Dark/light mode toggle
- [ ] Firefox support

---

## Roadmap

- **v1.0** — Core Gmail panel with action items view *(current)*
- **v1.1** — Direct Notion task database push
- **v1.2** — Scheduled daily briefing email to Notion
- **v2.0** — Multi-provider AI support

---

## License

MIT — free to use, modify, and distribute.

---

Built with ❤ by [Livepeer Foundation](https://livepeer.org) and [Surfcoast AI](https://surfcoastai.com.au)
