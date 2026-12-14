# Map templates

Two map templates you can fill with your own information. Nothing is fixed: the name, words,
colours, categories, pins, phone numbers and news are all yours to change, and you can do it
on screen with the **✎ Edit** button, without touching any code.

> **🤖 Using an AI?** Step-by-step for **Claude Code, Codex, Cursor, GitHub Copilot, Gemini CLI**
> and AI chats: **[USE-WITH-AI.md](USE-WITH-AI.md)**. Quick start: **Use this template** (or
> `git clone https://github.com/thesandoman/map-templates.git`), open the folder in your AI, and ask.

| Folder | What it is | Comes from |
|---|---|---|
| [`live-dashboard-template/`](live-dashboard-template/) | A full-screen live map: status bar, layer chips, pins, news ticker, and Help / News / Add / Data / Info tabs | The Sanroo (แสนรู้) live map |
| [`discover-map-template/`](discover-map-template/) | A page of places or events on a map, with filter chips, cards and a list view. Optional Mapbox 3D map, like Jurrgun ([setup steps](discover-map-template/README.md#use-mapbox-optional-like-the-jurrgun-map)) | The Jurrgun (BKK Social) Discover map |

Each folder works on its own, so you can copy just the one you need.

## Start in one minute

1. Download this repository (green **Code** button → **Download ZIP**) and unzip it, or click
   **Use this template** for your own GitHub copy.
2. Open a template folder and double-click **`index.html`**. It opens in your browser.
3. Press **✎ Edit** and change things: add pins or places, rename layers, pick colours.
4. Your edits are saved in that browser. To keep them for good, or to put the map online,
   press **Download my-…js** in the editor's **Save / load** tab and put the downloaded file
   in the folder, in place of the old one.

You need an internet connection: the map engine and the map pictures load from the web.

The discover map can also run on **Mapbox** with 3D buildings, like the Jurrgun map. You need a
free Mapbox account and a public token: see
[discover-map-template → Use Mapbox](discover-map-template/README.md#use-mapbox-optional-like-the-jurrgun-map).

## Use your own AI to fill it in or change it

**Any AI chat (ChatGPT, Claude, Gemini…):** press **✎ Edit → 🤖 Use your AI**, write what you
want ("add 20 cafés in Chiang Mai", "make it a Thai and English air-quality dashboard",
"use dark blue"), press **Copy the request**, paste it into your AI, then paste its answer back
and press **Apply**. The request already carries your current content and the rules the AI
needs, so it answers with a complete, working update. Then download your file as usual.

**An AI that can open this folder (Claude Code, Codex, Cursor, GitHub Copilot, Gemini CLI):**
open the folder in it ([how, for each tool](USE-WITH-AI.md)) and just ask, for your information *or* for changes to how the page
looks and works ("add a phone number to each card", "put the list beside the map on desktop").
`AGENTS.md` tells these tools how the templates are built and what to keep working;
`CLAUDE.md`, `GEMINI.md` and `.github/copilot-instructions.md` point them to it.

Check what any AI adds, especially map positions, phone numbers and opening hours.

## Put it online for free

Any static web host works, because each template is just a folder of files.

- **GitHub Pages:** fork this repository, then Settings → Pages → Deploy from branch → `main`.
  Your maps appear at `https://<your-name>.github.io/<repo>/live-dashboard-template/` and
  `…/discover-map-template/`.
- **Netlify or Cloudflare Pages:** drag the template folder onto their "deploy" page.

Remember to replace `my-dashboard.js` / `my-places.js` with your downloaded copy first, or
visitors will see the example content.

## What changed

See [CHANGELOG.md](CHANGELOG.md).

## Licence

MIT (see [LICENSE](LICENSE)). The map engine (MapLibre GL, BSD) and the map data
(© Esri, HERE, Garmin, © OpenStreetMap contributors) keep their own licences. Mapbox GL JS,
used only when you add a Mapbox token, is under the Mapbox Terms of Service.
