# Český — Czech Flashcards (PWA)

A small installable web app for learning Czech. You say or type English, get an
idiomatic Czech translation (with a word-by-word breakdown, a grammar note, and
related expressions), it becomes a double-sided flashcard, and you review on a
spaced-repetition schedule. Works offline; all data lives on your device.

For the **why** behind the design (palette, grammar logic, SRS math, etc.) see
[`NOTES.md`](./NOTES.md). For working on this with Claude Code, see
[`CLAUDE.md`](./CLAUDE.md).

## Project structure
```
cesky-pwa/
├─ index.html            ← the entire app: HTML + CSS + JS, no build step
├─ manifest.webmanifest  ← makes it installable (name, icons, colors)
├─ sw.js                 ← service worker: offline caching of the app shell
├─ icon-192.png          ← app icons
├─ icon-512.png
├─ maskable-512.png
├─ apple-touch-icon.png
├─ README.md
├─ NOTES.md              ← design decisions + feature reference
└─ CLAUDE.md             ← guide for editing with Claude Code
```
There is **no framework, no bundler, and no dependencies.** Everything runs as
plain files. Edit `index.html` and reload.

## Run it locally
A service worker needs a "secure context," which includes `localhost`, so:
```
cd cesky-pwa
python3 -m http.server 8000
```
Then open <http://localhost:8000>. Install, offline, and swipe all work here.
(Opening `index.html` as a `file://` path will show the UI but the service
worker and install won't activate.)

## Put it online (for use on your phone)
Host the folder anywhere that serves static files over HTTPS:
- **Netlify Drop** — drag the folder onto <https://app.netlify.com/drop>.
- **GitHub Pages** — push to a repo, enable Pages on the branch.
- **Cloudflare Pages / Vercel** — new project, static, no build command.

Then open the HTTPS URL on your phone → Add to Home Screen (iOS Safari: Share →
Add to Home Screen; Android Chrome: ⋮ → Install app).

## One-time setup: translation key
Translation uses your own Anthropic account. In the app, tap ⚙ and paste a key
from <https://console.anthropic.com/settings/keys>. It is stored only in this
device's browser. Review and cards work fully offline and cost nothing.

## Backups
Deck tab → **Export** downloads a JSON backup (and copies it to the clipboard);
**Import** restores it. Data lives in the browser's local storage, so export now
and then, and remember that clearing the browser's site data erases the deck.
```
```
