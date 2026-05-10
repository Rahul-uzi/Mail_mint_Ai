# MailMint AI

MailMint AI is a Chrome Extension side-panel assistant for drafting, replying to, summarizing, and polishing emails. It reads useful page context, works with multiple AI providers, stores preferences locally, and lets you insert generated drafts back into an open email compose box.

## Screenshots

These are real Chrome/Gmail screenshots with personal inbox details redacted.

### Compose - Lavender

![MailMint AI compose lavender screen](./readme-assets/screenshots/01-compose-lavender-redacted.png)

### Smart Reply - Midnight

![MailMint AI smart reply midnight screen](./readme-assets/screenshots/02-smart-reply-midnight-redacted.png)

### Tools - Mint

![MailMint AI tools mint screen](./readme-assets/screenshots/03-tools-mint-redacted.png)

### Vault - Sunset

![MailMint AI vault sunset screen](./readme-assets/screenshots/04-vault-sunset-redacted.png)

### Compose - Ocean

![MailMint AI compose ocean screen](./readme-assets/screenshots/05-compose-ocean-redacted.png)

### Settings - Ocean

![MailMint AI settings ocean screen](./readme-assets/screenshots/06-settings-ocean-redacted.png)

## What It Does

- Drafts new emails from a short prompt, recipient, tone, and length.
- Writes smart replies from pasted email context.
- Summarizes long email chains and suggests a reply.
- Extracts commitments, action items, deadlines, and follow-ups.
- Analyzes tone and sentiment before sending.
- Saves writing samples in a local Style Vault so future emails can match your voice.
- Supports Anthropic, Gemini, Groq, and OpenAI through your own API keys.

## Product Flow

1. Open MailMint AI from the Chrome extension icon.
2. The side panel loads beside the current browser tab.
3. The background worker asks the content script for readable page context.
4. The content script extracts useful details from Gmail, Outlook, LinkedIn, job posts, articles, or generic pages.
5. The side panel combines your prompt, selected tone, page context, and optional Vault samples.
6. MailMint AI sends the final prompt directly to your selected AI provider.
7. The generated draft appears in the side panel.
8. You can refine, copy, save to Vault, or insert the draft into an open compose box.

## Architecture

MailMint AI is a Manifest V3 Chrome Extension with a local-first design.

```text
mailmint-ai/
  manifest.json          Extension metadata, permissions, host access, side panel entry
  background.js          Service worker that opens the side panel and coordinates page reads
  content.js             Page/content extractor and compose-box insertion helper
  sidepanel.html         Main extension UI
  sidepanel.css          Themes, layout, controls, cards, and responsive styling
  sidepanel.js           App state, settings, AI provider calls, tools, Vault, UI events
  icons/                 Extension icons and legacy visual assets
  readme-assets/         Redacted screenshots and README media
```

### Core Modules

- `manifest.json`: declares permissions such as `activeTab`, `scripting`, `storage`, and `sidePanel`.
- `background.js`: opens the side panel and asks the active tab for page context.
- `content.js`: detects page type, extracts readable context, and inserts generated text into Gmail-style compose boxes.
- `sidepanel.js`: owns app state, provider settings, AI calls, email generation, tools, Vault storage, and demo preview states.
- `sidepanel.css`: provides the full visual system and themes: Obsidian, Ocean, Lavender, Midnight, Mint, Sunset.

## Data And Privacy

MailMint AI does not use a custom backend. API keys, theme preferences, your name, default tone, and Vault samples are stored with `chrome.storage.local` on your own device.

When generating text, the browser sends the composed prompt directly to the AI provider you selected. Saved Vault data stays local unless you explicitly include it in a generation request.

## How To Run

### Run As A Chrome Extension

1. Open Chrome.
2. Go to `chrome://extensions`.
3. Turn on `Developer mode`.
4. Click `Load unpacked`.
5. Select the `mailmint-ai` folder.
6. Pin or open the extension, then click its icon to launch the side panel.
7. Open Settings, choose an AI provider, paste your API key, and save.
8. Open Gmail or any useful context page and start composing.

### Local UI Preview

No build step is required. You can preview the side panel UI by opening:

```text
sidepanel.html
```

Demo preview states are available for screenshots and design checks:

```text
sidepanel.html?demo=compose
sidepanel.html?demo=reply
sidepanel.html?demo=tools
sidepanel.html?demo=vault
```

## How To Use

### Compose

1. Select tone and length.
2. Add a recipient if helpful.
3. Write a short instruction like `Ask for a 20-minute product demo next week`.
4. Click `Generate Email`.
5. Copy, refine, save to Vault, or insert the draft into Gmail.

### Reply

1. Paste the email you received.
2. Pick a reply tone and goal.
3. Add any required points.
4. Click `Draft Reply`.
5. Review and insert or copy the response.

### Tools

- `Email Chain Summarizer`: turns long threads into a summary and suggested reply.
- `Commitment Tracker`: finds promises, owners, action items, and deadlines.
- `Follow-up Drafter`: writes a polite follow-up after a chosen number of days.
- `Tone & Sentiment Analyzer`: explains how a draft may be perceived.

### Vault

Use the Style Vault to save strong examples of your writing. MailMint AI can retrieve relevant samples while drafting so generated emails better match your tone, wording, and structure.

## Development Workflow

1. Edit `sidepanel.html`, `sidepanel.css`, or `sidepanel.js` for UI changes.
2. Edit `content.js` for page extraction or compose insertion behavior.
3. Edit `background.js` for extension lifecycle or tab-message coordination.
4. Reload the extension in `chrome://extensions`.
5. Reopen the side panel and test inside Gmail or the local preview.

## Screenshot Refresh

The README screenshots are redacted copies of real extension screenshots. If the UI changes, add updated safe images to `readme-assets/screenshots/` and update the links in this README.

## Notes

- This project is a browser extension, not a Node or server app.
- There is no install/build command for normal use.
- API calls require your own provider key.
- Insert actions work best when a Gmail compose box is already open.
