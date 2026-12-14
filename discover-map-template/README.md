# Discover map template

A page of places or events on a map, from the Jurrgun (BKK Social) Discover map:
one-tap category chips, a "Free" chip, numbered pins where several things share a
spot, a card for each place, a "my location" button that sorts cards by distance,
and a Map / List switch. Use it for events, shops, cafés, volunteer spots, anything with a place.

## Make it yours

**On screen:** open `index.html`, press **✎ Edit**.

| Editor tab | What you change |
|---|---|
| Places | Add, edit or delete places |
| Categories | The filter chips (icon, id, name), and whether to show a "Free" chip |
| Page & look | Title, intro line, language of the map's own words, colours, font, start view, Mapbox |
| 🤖 Use your AI | Copy a ready-made request to any AI chat, paste the answer back, apply |
| Save / load | Download `my-places.js`, export or import JSON/CSV, start blank, undo |

Edits stay in your browser until you press **Download my-places.js** and put that file in
this folder, in place of the old one.

**With your AI:** press **✎ Edit → 🤖 Use your AI**, say what you want, copy the request into
ChatGPT, Claude, Gemini or any AI chat, paste its answer back and press **Apply**. With an AI
that can open this folder (Claude Code, Codex, Cursor, Copilot), just ask it: `AGENTS.md` tells it
how this map is built, so it can also change the look or add features.

**By hand:** open `my-places.js` in any text editor. Every setting is explained there.

## Putting a place on the map

Any of these works:

- **🎯 Tap the map** in the place form.
- **Paste a full Google Maps link** (the long one with `@13.74,100.53` in it). Short
  `maps.app.goo.gl` links don't contain the position, so open them first and copy the long link.
  OpenStreetMap and Apple Maps links work too.
- **Type the latitude and longitude.**

A place with no position is still listed, under the map and in the List view.
Tick **Only roughly here** when you only know the area: the pin is drawn dashed.

## Use Mapbox (optional, like the Jurrgun map)

The Jurrgun Discover map runs on **Mapbox**: a 3D city with buildings and landmarks, day and
night light, and a satellite view. This template does the same once you give it a Mapbox
**public token**. Without one it shows a free flat map (Esri / OpenStreetMap), so this step is optional.

You don't install anything: the page loads Mapbox GL JS (version 3.34.2) from the web by
itself as soon as a token is set.

### 1. Make a Mapbox account

1. Go to [mapbox.com](https://www.mapbox.com) → **Sign up**. It's free to start.
   Mapbox may ask for a card. Web maps have a free monthly allowance
   (50,000 map loads a month when this was written). Check [mapbox.com/pricing](https://www.mapbox.com/pricing).
2. Sign in to your [account page](https://account.mapbox.com).

### 2. Get a public token

1. Open **[Tokens](https://account.mapbox.com/access-tokens/)**.
2. Click **Create a token**. Name it after your map (e.g. "my discover map").
   Keep only the **public scopes** ticked (the default). Never tick secret scopes.
3. Under **URL restrictions**, add the address where your map will live, e.g.
   `https://your-name.github.io/`. Then nobody else can run up usage on your account with it.
   To try it on your own computer too, also add `http://localhost:8000` (see step 4).
4. Click **Create token** and copy it. A public token starts with **`pk.`**.

Use only `pk.` tokens. A secret token (`sk.`) must never go in this folder: anything in it is
readable by everyone once the page is online. The editor warns you if you paste one.

### 3. Put the token in the map

- **On screen:** ✎ Edit → **Page & look** → **Mapbox map** → paste the token. The page reloads
  with Mapbox. Choose **Standard (3D city)** or **Satellite**, day, night or follow the device,
  and whether to tilt the view and show 3D buildings.
- **Or by hand:** in `my-places.js`, set `mapbox: { token: "pk.…" }`.

Then download `my-places.js` as usual (Save / load), so the token is in the file you publish.

### 4. Try it on your computer

A token restricted to your website's address won't work when you double-click `index.html`,
because the browser has no web address for a file. Serve the folder instead:

```bash
cd path/to/discover-map-template
python3 -m http.server 8000
```

Then open http://localhost:8000. That works if you added `http://localhost:8000` in step 2.
For a quick try you can also use your account's **Default public token**, which has no
restriction. Swap it for the restricted one before you publish.

### 5. Optional: keep a copy of Mapbox GL JS yourself

The page loads Mapbox GL JS from jsDelivr. To host it yourself instead, download
[`mapbox-gl.js`](https://cdn.jsdelivr.net/npm/mapbox-gl@3.34.2/dist/mapbox-gl.js) and
[`mapbox-gl.css`](https://cdn.jsdelivr.net/npm/mapbox-gl@3.34.2/dist/mapbox-gl.css) into a
`mapbox/` folder here. Then change `MAPBOX_GL` near the top of the Mapbox section in `app.js` to `"mapbox/mapbox-gl"`.

### Good to know

- If Mapbox doesn't load (no internet, bad token), the page falls back to the free map and says so.
- To turn Mapbox off, clear the token. The page reloads with the free map.
- Mapbox counts each visit to your map against your account and receives the visitor's
  basic request details. Mention Mapbox in your privacy notice if you have one.

## Lots of places? Use a spreadsheet

Edit → Save / load → **Download places as CSV**, fill it in Excel or Google Sheets, save as CSV,
and **Load** it back. Columns: `id, title, icon, category, lat, lng, mapLink, when, where,
price, free, featured, full, area, link, image, note` (`free`/`featured`/`full`/`area` take yes or no).

## Files

| File | What it is |
|---|---|
| `my-places.js` | **Your content.** The only file you need to change |
| `index.html`, `app.js`, `style.css` | The page, how it works, how it looks |
| `sv-map/` | The map itself (pins, chips, cards, key). Colours come from CSS variables |
