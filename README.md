# Loot Sheet Builder — Free Fantasy RPG Inventory & Loot Table Maker

A single-page, no-signup, no-backend web tool for **game masters and indie developers**.
Drag weapon icons into slots, edit each item's name / rarity / ATK / description, pick a theme, then download a
print-ready **PNG loot sheet** or export **JSON**.

**Live:** https://subeenstudio.github.io/rpg-loot-builder/

![Loot Sheet Builder preview](screenshot.png)

## Features

- **Drag & drop or click** — drag the 10 built-in sample weapon icons onto any slot, or click an icon to drop it into the selected slot. Drag a filled card onto another slot to swap them.
- **Slot editor** — item name, rarity (Common / Uncommon / Rare / Epic / Legendary), ATK / Power, description (120 chars), and a custom icon upload (auto-resized to 256 px PNG, stored locally).
- **Layout & themes** — 3×2 up to 5×5 grid (3, 4 or 5 columns × 2–5 rows) and 4 themes: Obsidian Night, Parchment, Emerald Grove, Royal Crimson.
- **PNG export** — renders the exact sheet at 2400 px wide (2× of the 1200 px logical layout) straight to a canvas — no libraries, no server. Crisp for Discord, print or VTTs.
- **JSON export / import** — save a sheet, share it, or feed it to your own scripts. Schema below.
- **Quality-of-life** — undo / redo (Ctrl+Z / Ctrl+Shift+Z), Roll Loot (fills empty slots), Clear Sheet, `Delete` clears the selected slot, arrow keys move the selection, and the sheet auto-saves in `localStorage`.
- **Zero dependencies** — vanilla HTML/CSS/JS in one `index.html`. Works offline by simply opening the file. Sample icons are embedded as data URIs in `icons.js`, so PNG export stays un-tainted even on `file://`.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole app (HTML + CSS + JS, ~83 KB). Includes commented Google AdSense placeholders. |
| `icons.js` | 10 sample weapon icons (256 px PNG data URIs + name / rarity / ATK / description). |
| `contact-sheet-thumb.jpg` | Small promo thumbnail of the full 60-icon pack. |
| `screenshot.png` · `og-image.png` | Preview screenshot for the README and the 1200×630 social/OG card. |

## Run locally

Open `index.html` in any modern browser — that's it. Or serve the folder:

```bash
python3 -m http.server 8000
# then open http://localhost:8000/
```

## Deploy on GitHub Pages

1. Fork / clone this repo (or upload the files to a new public repo).
2. **Settings → Pages → Build and deployment → Source: Deploy from a branch → `main` / `/ (root)` → Save**.
3. Wait ~1 minute: `https://<username>.github.io/rpg-loot-builder/`.

## JSON format

```json
{
  "app": "loot-sheet-builder",
  "version": 1,
  "title": "Goblin Warren — Loot Cache",
  "subtitle": "Session 04 · Treasure & Drops",
  "theme": "obsidian",
  "columns": 4,
  "rows": 3,
  "showCredit": true,
  "items": [
    {
      "name": "Runeblade Longsword",
      "rarity": "epic",
      "atk": 24,
      "desc": "Ancient runes flicker along the blade and hum when danger is near.",
      "icon": "runeblade-longsword",
      "src": null
    },
    null
  ]
}
```

- `items` has `columns × rows` entries; `null` = empty slot.
- `icon` is one of the 10 built-in sample ids (`runeblade-longsword`, `ember-claymore`, `crystal-broadsword`, `shadowfang-dagger`, `golden-ceremonial-axe`, `thunder-maul`, `frost-dwarven-hammer`, `composite-recurve-bow`, `storm-staff`, `flame-grimoire`).
- `src` holds a data URL for a user-uploaded icon (`icon` is then `null`).
- `atk` may be `null` (no ATK pill shown).
- `rarity` is one of `common` `uncommon` `rare` `epic` `legendary`.

## Monetization hooks

- Header button + bottom banner + sidebar card link to the full 60-icon pack:
  **"Get all 60+ RPG Weapon Icons ($3.99)"**
  - Itch.io: https://subeenstudio.itch.io/fantasy-rpg-weapons-combat-gear-60-icons
  - Payhip: https://payhip.com/b/bxCdq
- **Google AdSense is not active yet.** Two commented containers are ready in `index.html`:
  - `<head>`: the `adsbygoogle.js` loader tag (replace `ca-pub-XXXXXXXXXXXXXXXX`).
  - Body: `AD SLOT A` (top leaderboard) and `AD SLOT B` (in-content) — uncomment, fill `data-ad-client` / `data-ad-slot`, and optionally place an `ads.txt` at the repo root.

## Credits & license

- Code & design: SuBeen Studio — free to use, modify and self-host (MIT).
- Sample icons come from the paid pack **"Fantasy RPG Weapons & Combat Gear — 60 Icons"** (SuBeen Studio, AI-assisted with post-processing). They are included here as a small preview for the builder: personal & commercial use in games, streams and design projects is allowed, but the icon files themselves may **not** be resold, redistributed as-is, or included in a competing asset pack / stock service.
- Links: [Itch.io](https://subeenstudio.itch.io/fantasy-rpg-weapons-combat-gear-60-icons) · [Payhip](https://payhip.com/b/bxCdq) · [Ko-fi](https://ko-fi.com/subeenstudio)
