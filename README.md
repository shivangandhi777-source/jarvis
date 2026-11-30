# JARVIS - my phone assistant (PWA)

![JARVIS demo](https://github.com/user-attachments/assets/938547dd-c52a-4903-802e-761b4e7584c6)

*Short demo: home screen, apps, settings and the chat. Screens are from the real app with sample text only.*

## Screenshots

| Home | Apps | Settings | Chat |
|---|---|---|---|
| <img src="https://github.com/user-attachments/assets/7a0b3e36-e51a-4322-bedf-187dbd757558" width="180"> | <img src="https://github.com/user-attachments/assets/59817b5e-5c6c-4b8d-9b0d-d9e3775b60f2" width="180"> | <img src="https://github.com/user-attachments/assets/89a14771-fffb-4ade-a6e5-c9bc9d755c89" width="180"> | <img src="https://github.com/user-attachments/assets/4dbb6b7d-3eb0-4330-9411-c72b67db3446" width="180"> |

My own Iron-Man-style assistant that runs as a web app on my phone. One HTML file, no build step, everything free, no payments.

Open `index.html` on a phone (or serve this folder over HTTPS) and use "Add to Home Screen" to install it.

## Laptop layout and looks (v72)

On a wide screen (1000 px or more) the same app switches to a dashboard layout: a left sidebar (Home, Chat, Apps, Files, Music, Memory, Agents, Skills, Models, Accounts, Connections, Projects, Activity, Settings), a mountain banner with a greeting, and cards. The real JARVIS panels open inside it. The phone layout is unchanged.

There are six calm, nature-style looks: Fuji Dawn, Swiss Meadow, Iceland Dusk, NZ Still Lake, Japan Autumn and Swiss Winter. A look changes the whole theme (colours, fonts, banner). The look rotates daily; the look bar has Next look, Keep this look, pick a look, and All / Light only / Dark only. The choice is saved in the browser.

Known limits: tested in headless Chrome only. Voice, camera and real AI replies need a key and browser permissions on your own device.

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
