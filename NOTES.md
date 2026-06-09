# NOTES — design decisions & feature reference

This file records *why* things are the way they are, so the project keeps its
context when it moves to a new editor or collaborator.

## What it is
English → idiomatic Czech learning tool with spaced-repetition flashcards.
Single-file vanilla-JS PWA. Built to be installed on a phone and used daily.

## Architecture
- **Everything is in `index.html`**: a `<style>` block, the markup shell
  (header / `#view` / `#nav`), and one `<script>` IIFE.
- **No build step, no dependencies.** Fonts come from Google Fonts via `@import`.
- **State**: a module-level `state` object (current tab, input, result, flags)
  plus a `cards` array. `render()` rebuilds the active tab's HTML into `#view`
  and `#nav`. Click handling is **event-delegated** via `data-act` attributes on
  a single listener on `#view`. Inputs that must keep focus (the English
  textarea, the context field) and the swipe gesture are bound directly after
  each render rather than re-rendering on every keystroke.
- **Persistence**: `localStorage`.
  - `cesky_cards_v1` — the deck (JSON array of card objects)
  - `cesky_apikey` — the user's Anthropic key
  - `cesky_gender` — `'male'` | `'female'` (default `female`)
  - `cesky_lang` — `'en'` | `'zh'` (default `en`)

## Translation
- Direct browser call to `https://api.anthropic.com/v1/messages` with headers
  `x-api-key`, `anthropic-version: 2023-06-01`, and
  `anthropic-dangerous-direct-browser-access: true` (required for browser CORS).
- Model: `claude-haiku-4-5-20251001` (cheap + fast; fine for translation).
- The key is the user's own, stored locally — this avoids needing a backend.
  Never hard-code a key in the source.
- `prompt(en)` assembles: base instruction + **gender clause** + optional
  **context clause** + **explanation-language clause**, and asks for JSON only:
  `{czech, breakdown:[{cz,en}], grammar, related:[{cz,en}]}`.

## Language logic (the Czech-specific reasoning)
- **Speaker gender** (Settings): Czech marks the speaker's own gender in
  past-tense verbs, conditionals, l-participles, and adjectives describing the
  speaker (e.g. *Mohl bych* vs *Mohla bych*). The prompt instructs the model to
  apply masculine/feminine forms **only to the first-person speaker**, not to
  other people or objects in the sentence. Changing this affects new
  translations only; saved cards are not rewritten.
- **Context field** (Learn screen, optional): free text like "to a café barista"
  or "to a close friend." Drives formality (informal *tykání* vs polite/formal
  *vykání*), politeness markers (*prosím*), and register (*kafe* vs *káva*). It
  is intentionally **not cleared after saving a card**, so multiple lines in the
  same setting don't need retyping.
- **Interface language** (Settings): `en` / `zh`, default `en`. All UI strings
  live in `T.en` / `T.zh`; `t(key)` reads the current language. The explanation
  fields (breakdown glosses, grammar, related glosses) are generated in the UI
  language too. Czech content itself is never translated.

## Cards
Each card stores: `english, czech, breakdown[], grammar, related[]`, plus SRS
fields. Earlier removed: phonetic respelling and IPA (replaced by the
breakdown/grammar/related sections per design feedback — audio via 🔊 covers
pronunciation). The result card and the (flipped) review card both render these
sections via `detailBlock(card)`. Each **related expression** has its own 🔊
button (`data-act="speakText"`).

## Spaced repetition
- `schedule(card, rating)` is an **SM-2-lite** function. Ratings used internally:
  `again | hard | good | easy` (the engine still supports all four).
- **The review UI exposes only two**, by design: 记得 / 不记得 (Got it / Forgot).
  - 记得 → `good`  (interval grows by the ease factor)
  - 不记得 → `again` (resets, due again in 5 minutes)
- A card is "due" when `due <= now`. "Mastered" pill counts `reps >= 3`.

## Review interaction (tap + swipe)
- Tap the card to flip (English → Czech + 🔊).
- Two buttons after flipping: 记得 (left, green) / 不记得 (right, garnet).
- **Swipe** the card: **left = 记得 (good)**, **right = 不记得 (again)**.
  Threshold 90px; the card follows the pointer, tilts, shows a corner "stamp"
  (yes on the left, no on the right), and flings off-screen past the threshold.
  Implemented with Pointer Events in `attachSwipe(el)`; a small move counts as a
  tap (flip), a large move counts as a swipe (rate). Buttons inside the card are
  excluded so the 🔊 button still works.

## Visual design
- **Palette** (CSS vars): paper `#E7E5DD`, surface `#F6F4EC`, ink `#1B1A17`,
  garnet `#7C2B2B` (primary / "due" / male toggle), slate `#36454E`,
  good-green `#3D6B4F`, hairline `#CCC7B8`. Quiet, stone-like; garnet is the one
  saturated accent (Bohemian garnet).
- **Type**: *Fraunces* for Czech/display text (good diacritic support, a little
  character), *Inter* for UI.
- **Motif**: a small clipped/faceted corner on cards (a restrained nod to Czech
  cubism). The app icon is a paper `Č` on garnet with a faceted diamond.

## Known constraints
- Web Speech voice input is best on Android/Chrome; iOS Safari support varies, so
  typing is always available and the mic button hides when unsupported.
- Czech TTS quality depends on a Czech voice being installed on the device.
- Swipe needs a real touch/pointer surface; embedded preview frames may not pass
  gestures through — test on a real device or `localhost`.
