# SachCheck — WhatsApp Forward Checker (Demo)

Paste a WhatsApp forward — Urdu, English, or Roman Urdu — and SachCheck itemises the classic misinformation red flags, gives a verdict, a verification checklist, and a polite reply you can copy back into the group.

> **Honest limits:** This demo looks for common red-flag patterns only. It **cannot prove a message true or false**, and a clean score does not mean a message is correct. Always verify important claims from a named, trustworthy source before sharing.

## Problem

Family and community WhatsApp groups in Pakistan are flooded with recycled forwards: miracle cures, prize scams, and alarming "share before delete" messages in a mix of Urdu script, Roman Urdu and English. Most people have no quick way to judge a forward, and correcting one politely in a group is socially awkward. SachCheck gives both: an instant red-flag breakdown and a ready-made respectful reply.

## Features

- **Heuristic checks tuned for Urdu / Roman Urdu / English forwards**
  - Sensational words (breaking, miracle, *foran*, *hairan kun*, بریکنگ، معجزہ…)
  - Urgency and sharing pressure ("share before delete", *foran share karein*, *aage bhejein*, فوراً شیئر کریں…)
  - Excessive ALL-CAPS, `!!!`/`???` punctuation, and heavy emoji/alarm symbols
  - Missing source attribution vs. a named source/link (a good sign, scored negatively)
  - Miracle-cure and absolute health claims (100%, guaranteed, *nuskha*, *shifa*…)
  - Money/prize claims and requests for personal details (CNIC, bank details, OTP…)
  - Unnamed authorities ("a doctor said…", *ek doctor ne kaha*…)
  - Old-date mentions that suggest a recycled forward
- **Score (0–100) + verdict:** *Likely misleading* / *Needs verification* / *No obvious red flags*, with every check itemised and the matched words shown as evidence
- **Verification checklist:** how to confirm the claim yourself before sharing
- **Copyable polite reply** in Urdu or English to send back in the group
- **3 labelled sample forwards** (miracle cure, prize scam, sourced notice) to try instantly
- **Urdu/English toggle** with correct right-to-left layout for Urdu
- **Optional language-model second opinion:** bring your own OpenAI-compatible API key (kept only in page memory); without a key, everything works fully offline
- **Private by default:** no message leaves the browser unless you explicitly use your own API key

## How to run

No build step, no dependencies:

1. Open `index.html` in any modern browser (double-click / `file://` works), **or**
2. Serve the folder, e.g. `python3 -m http.server` and open `http://localhost:8000`.

Paste a forward and press **Check this message**, or click a sample.

## Tech stack

- Single self-contained `index.html` (inline CSS + vanilla JavaScript)
- Hand-built multilingual heuristic dictionaries and scoring rules
- Optional `fetch` call to a user-supplied OpenAI-compatible chat-completions endpoint
- No CDN, no external fonts or images, works offline

## Screenshots

<!-- Placeholder: add screenshots here, e.g. ![SachCheck demo](screenshots/demo.png) -->
_Screenshots to be added._

## Future scope

- Larger, community-maintained Urdu/Roman Urdu phrase dictionaries and spelling-variant handling
- Reverse-image and old-forward lookup against a database of known recycled messages
- Source-reputation list for Pakistani outlets and official departments
- Browser extension / WhatsApp share-target so a forward can be checked in one tap
- Fine-tuned small classifier trained on labelled Urdu forwards, with the heuristic evidence kept for explainability

## Author

Muhammad Ahsan Zafar — Bahawalpur, Pakistan. Portfolio demo project; feedback welcome.
