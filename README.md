# JARVIS - my phone assistant (PWA)

My own Iron-Man-style assistant that runs as a web app on my phone. One HTML file, no build step, everything free, no payments.

Open `index.html` on a phone (or serve this folder over HTTPS) and use "Add to Home Screen" to install it.

## What it does

- Voice in / voice out (Web Speech API), with security levels A-D; every sensitive action asks first.
- Chat workspace with attachments, sidebar and auto-sort.
- Modes: study, shayari, game, plus a live mode.
- Memory manager and skills with safety checks (no links, no HTML, no override wording).
- Accounts screen: read-only viewers for Gmail, Google Calendar, Google Drive, Outlook mail, Outlook Calendar, OneDrive, Notion and Linear. You paste a short-lived token from the official site; it is kept in memory only, erased after every load, and never sent to the AI. Nothing can be sent, changed or deleted.
- Works offline after the first load (service worker).

## Files

- `index.html` - the whole app
- `sw.js` - offline cache
