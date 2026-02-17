# MailLens ✉

> See your inbox differently. Action items first. Everything else summarised.

MailLens is a free Chrome extension that uses AI to cut through your Gmail inbox. Instead of scrolling through 50 emails, you get two things: **what needs your attention**, and **a one-line summary of everything else**.

Powered by Google Gemini. Open source. No subscription required.

---

## What it looks like

When you open Gmail and click MailLens, a panel slides in showing:

**Action Items** (emails needing a reply or decision, ranked High / Medium / Low)
```
🔴 HIGH   Reply confirming meeting time | From: Sarah | Re: Q1 Planning
🟡 MED    Review and approve draft | From: Tom | Re: Partnership Proposal
🟢 LOW    Respond when you have a chance | From: Alex | Re: Intro call
```

**Everything Else** (one line each, no action needed)
```
Newsletter Co. | Weekly industry roundup — AI trends edition
GitHub | Your pull request was merged successfully
Xero | Invoice #1042 has been paid
```

---

## Installation — Step by Step

No coding required. Takes about 5 minutes.

### Step 1 — Download MailLens

1. Go to the [Releases page](../../releases)
2. Download the file called **maillens-extension.zip**
3. Find the downloaded file on your computer (usually in your Downloads folder)
4. **Unzip it** — double-click on Mac, or right-click → "Extract All" on Windows
5. You'll get a folder called **maillens** — move it somewhere safe like your Documents folder

---

### Step 2 — Install in Chrome

1. Open Chrome and type **chrome://extensions** in the address bar, then press Enter
2. In the top-right corner, turn on **Developer mode** (toggle switch)
3. Click the **Load unpacked** button that appears
4. Select the **maillens** folder you unzipped in Step 1
5. MailLens will appear in your extensions list with a ✉ icon

> **Tip:** Pin it to your toolbar — click the puzzle piece icon (🧩) in Chrome's top-right corner, find MailLens, and click the pin icon.

---

### Step 3 — Get a Free Gemini API Key

MailLens uses Google's Gemini AI to analyse your emails. You need a free API key to connect them.

1. Go to [aistudio.google.com/apikey](https://aistudio.google.com/apikey) — sign in with your Google account
2. Click **Create API Key**
3. Select an existing Google Cloud project, or click **Create new project**
4. Copy the key that appears (it starts with `AIza...`)

> **On cost:** The free tier works for light personal use. For daily use, you may need to enable billing on your Google Cloud account. Gemini 2.0 Flash costs roughly $0.10 per 1 million tokens — a typical inbox analysis costs a fraction of a cent. You can set a monthly spending cap in Google Cloud to stay in control.

---

### Step 4 — Configure MailLens

1. Click the MailLens icon (✉) in your Chrome toolbar
2. Paste your API key into the **Gemini API Key** field
3. Enter your **name**
4. Click **Save & Activate**
5. The status dot will turn green ✅

---

### Step 5 — Use it

1. Open [Gmail](https://mail.google.com)
2. Click **Analyse Inbox Now** from the MailLens popup, or click the **MailLens button** in the Gmail toolbar
3. The panel slides in within a few seconds

---

## Settings

| Setting | What it does |
|---|---|
| Gemini API Key | Your personal key from Google AI Studio |
| Your Name | Displayed in the panel header |
| Auto-analyse on Gmail open | Runs automatically every time you open Gmail |
| Show panel on right side | Toggle panel position left or right |

---

## Troubleshooting

**"No emails found"**
Make sure you're on the main Gmail inbox view before running the analysis.

**"Analysis failed: quota exceeded"**
Enable billing in [Google Cloud Console](https://console.cloud.google.com) — costs are minimal.

**"Could not connect to Gmail tab"**
Hard refresh Gmail (`Cmd+Shift+R` on Mac, `Ctrl+Shift+R` on Windows) and try again.

**Panel not appearing**
Go to `chrome://extensions`, find MailLens, click the refresh icon, then hard refresh Gmail.

---

## Privacy

Your emails never leave your browser except to go directly to Google's Gemini API — using **your own API key**, under **your own Google account**. There are no MailLens servers. No data is stored or logged anywhere outside of Google's standard API usage logs.

---

## Contributing

Pull requests welcome. Good first issues:
- [ ] Keyboard shortcut to open/close panel
- [ ] Copy action items to clipboard
- [ ] Support for Claude and GPT-4 as alternative AI providers
- [ ] Firefox support
- [ ] Light mode

---

## License

MIT — free to use, modify, and distribute.

---

Built with ❤ by [Surfcoast AI](https://surfcoastai.com.au)
