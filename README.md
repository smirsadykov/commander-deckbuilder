# ⚔︎ Commander Deckbuilder

A fast, installable **Progressive Web App** for building and analyzing *Magic: The Gathering* **Commander (EDH)** decks. No build step, no backend — a single `index.html` plus a service worker, powered by the free [Scryfall API](https://scryfall.com/docs/api).

👉 **Live app:** `https://smirsadykov.github.io/commander-deckbuilder/`

## Features

**Deckbuilding**
- Live card search with full Scryfall syntax (`t:dragon`, `c:wug`, `cmc<=3`, `o:draw`, exact `!"Sol Ring"`) **plus a visual filter panel** (color identity, type, rarity, mana-value range).
- Click art to smart-add; the first eligible legendary becomes your commander. **ℹ** opens a full card page (oracle text, all printings, USD/EUR/TIX prices, format legality, official rulings).
- **Color-identity enforcement** — off-color cards are flagged and blocked.
- 100-card singleton rule, with basic lands correctly exempt (stack any number).
- Deck list grouped by type and sorted by mana value; quantities for basics.
- **Multiple decks** — create, rename, duplicate, and switch between saved decks.
- Save/load to `localStorage`, plus text **import/export** (Moxfield/Archidekt-compatible).

**🎴 Playtest** — shuffle and draw an opening hand, London mulligan, draw step, turn counter; play cards to the battlefield, discard to the graveyard, and watch your library count down. Goldfish a deck without a table.

**❤︎ Life tracker** — in-person multiplayer Commander tool for 2–6 players: life totals (shift-click for ±5), a commander-damage grid (21 = dead), poison (10 = dead) and energy counters, monarch toggle, plus a d20 roller and coin flip.

**✦ Analyze calculator**
- **Land count** via Frank Karsten's Commander formula, compared to your actual lands.
- **Role coverage** vs. the standard template (ramp / card draw / removal / board wipes), inferred from oracle text.
- **Speed & playability** — estimated "comes online" turn, early-play count, curve health.
- **Synergy detection** — mechanical themes (counters, tokens, sacrifice, graveyard, landfall, spellslinger, aristocrats, …) and tribal clusters.

**PWA**
- Installable to home screen / desktop; runs standalone.
- Works offline — the app shell is precached and previously-viewed card images are cached.

## Run locally

It's a static site. Any static server works:

```bash
python3 -m http.server 8753
# open http://localhost:8753
```

> Service workers require `https://` or `localhost`, so opening `index.html` via `file://` won't register the worker (the app still runs).

## Deploy

Hosted on **GitHub Pages** from the `main` branch root. Push changes and Pages redeploys automatically. Bump the `CACHE` version in `service-worker.js` when shipping shell changes so clients update.

## Notes

- Role/theme detection is regex over oracle text, so counts are approximate — a card can match more than one role. The analyzer says so inline.
- Card data and images are © Wizards of the Coast, served via Scryfall. This is an unofficial fan tool.
