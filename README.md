# hide-gmail-ai

A minimal Chromium extension (Chrome, Edge) that hides the **AI Inbox** row in Gmail's left sidebar, including its click area, so the Inbox and Starred rows next to it are clickable across their full height. It is one stylesheet that runs only on `https://mail.google.com/*`; no permissions, no scripts.

Gmail also has a built-in switch: Settings → See all settings → Inbox → uncheck **Show AI Inbox**.

## Install (unpacked)

1. Download or clone this repository.
2. Open `chrome://extensions` (Chrome) or `edge://extensions` (Edge).
3. Turn on **Developer mode**.
4. Click **Load unpacked** and select the repository folder.
5. Reload Gmail.

The selector matches the English "AI Inbox" label, since Gmail offers AI Inbox in English only. If Gmail changes its markup, open an issue with the row's HTML (remove any personal details).
