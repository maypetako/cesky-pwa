# CLAUDE.md — guide for working on this project with Claude Code

This is **Český**, a single-file vanilla-JS PWA for learning Czech. Read
`NOTES.md` for the full rationale; this file is the working contract.

## Ground rules
- **Everything lives in `index.html`** — a `<style>` block, the markup shell, and
  one `<script>` IIFE. There is **no build step and no dependencies**. Don't add
  a framework or bundler unless explicitly asked.
- **Don't hard-code an API key** anywhere. Translation uses the user's own key
  from `localStorage` (`cesky_apikey`), sent with the
  `anthropic-dangerous-direct-browser-access: true` header. Model:
  `claude-haiku-4-5-20251001`.

## Conventions to follow
- **i18n: every user-facing string goes in BOTH `T.en` and `T.zh`** and is read
  via `t('key')`. Never inline a UI string in a view function. Czech learning
  content (the words being taught) is not translated.
- **UI is rendered as HTML strings** by view functions (`learnView`,
  `reviewView`, `deckView`, `settingsView`, `navView`, `resultCard`,
  `detailBlock`) and injected by `render()`. Clicks use **event delegation** via
  `data-act` (+ optional `data-*`) handled in the single `#view` listener; add a
  new branch there for new actions. Inputs/gestures that must survive re-render
  (textarea, context field, file input, swipe) are bound at the end of
  `render()`.
- **State** is the module-level `state` object + `cards` array. Persist deck
  changes with `saveCards()`. Settings use `getKey/setKey`, `getGender/setGender`,
  `getLang/setLang`.
- **Escape interpolated user/model text with `esc(...)`** when building HTML.

## Spaced repetition
`schedule(card, rating)` supports `again|hard|good|easy`. The review UI shows
only two: 记得 → `good`, 不记得 → `again`. Swipe left = `good`, right = `again`
(see `attachSwipe`).

## After editing — checks
- Sanity-check the script: extract the `<script>` and run `node --check`, or just
  load the page. Keep JSON in the translation prompt valid.
- **If you change anything cached by the service worker** (i.e. `index.html`,
  icons, manifest), **bump the cache name in `sw.js`** (e.g. `cesky-v1` →
  `cesky-v2`). Otherwise returning users keep getting the old cached version.
- Test locally with a secure context: `python3 -m http.server 8000` →
  <http://localhost:8000>.

## Deploy
Static host over HTTPS (Netlify / GitHub Pages / Cloudflare Pages / Vercel). No
build command.
