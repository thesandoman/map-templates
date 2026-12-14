# Use these templates with your AI

Get the templates onto your computer (or into your GitHub account), open them in your AI
tool, and ask in plain words. Every coding AI below reads this repository's instruction files
by itself, so it knows how the templates work before you type anything:

| File | Read by |
|---|---|
| `AGENTS.md` (top and in each template folder) | Codex, Cursor, GitHub Copilot, and most other coding AIs |
| `CLAUDE.md` | Claude Code (points to `AGENTS.md`) |
| `GEMINI.md` | Gemini CLI (points to `AGENTS.md`) |
| `.github/copilot-instructions.md` | GitHub Copilot |

You don't need to read or copy these files yourself.

---

## Step 1: get your own copy

Pick one.

**A. Your own GitHub copy (best if you'll put the map online or use a cloud AI)**
1. Sign in to GitHub and open https://github.com/thesandoman/map-templates
2. Click **Use this template → Create a new repository**, give it a name, and click **Create**.
3. Your copy's address is `https://github.com/<your-name>/<repo-name>`. Use it wherever
   these steps say `<your repo>`.

**B. A download, no GitHub account needed**
Click the green **Code** button → **Download ZIP**, then unzip it. You now have a
`map-templates` folder.

**C. With the command line**
```bash
git clone https://github.com/thesandoman/map-templates.git
```
Only want one template? Copy just that folder (needs Node.js):
```bash
npx degit thesandoman/map-templates/discover-map-template my-map
npx degit thesandoman/map-templates/live-dashboard-template my-dashboard
```
A single template folder has its own `AGENTS.md`, `CLAUDE.md` and `GEMINI.md`, so the AI still
knows what to do.

---

## Step 2: open it in your AI

### Claude Code

**Terminal**
```bash
cd map-templates          # or the folder you unzipped / copied
claude
```
**Claude desktop app:** open the **Code** tab, choose **Select folder**, and pick the `map-templates` folder.

**Or let Claude Code fetch it:** start `claude` in any folder and say:
> Clone https://github.com/thesandoman/map-templates and open it.

Claude Code reads `CLAUDE.md`, which loads `AGENTS.md`.

### Codex (OpenAI)

**Codex CLI**
```bash
npm install -g @openai/codex   # once
cd map-templates
codex
```
**Codex app or the Codex extension for VS Code / Cursor:** open the `map-templates` folder as your project.

**Codex in the cloud (chatgpt.com/codex):** it works on GitHub repositories, so use
**option A** in Step 1 first. Then connect your GitHub account in Codex and pick your copy as the environment.
Codex can open a pull request with its changes. Merge it on GitHub to keep them.

Codex reads `AGENTS.md` by itself.

### Cursor

1. Open Cursor.
2. **File → Open Folder…** and pick `map-templates`.
   Or, on the start screen, **Clone repo** and paste `https://github.com/thesandoman/map-templates.git` (or `<your repo>`).
3. Open the chat (**⌘L** on Mac, **Ctrl+L** on Windows) in **Agent** mode and ask.

Cursor reads `AGENTS.md` by itself.

### GitHub Copilot (VS Code)

1. In VS Code: **Command Palette** (**⌘⇧P** / **Ctrl+Shift+P**) → **Git: Clone** → paste the
   repository address. Or **File → Open Folder** on a downloaded copy.
2. Open **Copilot Chat** and switch it to **Agent** mode.

Copilot reads `.github/copilot-instructions.md` and `AGENTS.md`.
**Copilot on github.com:** with your own copy (option A), you can open an issue that describes
the change and assign it to Copilot. It answers with a pull request.

### Gemini CLI

```bash
npm install -g @google/gemini-cli   # once
cd map-templates
gemini
```
Gemini CLI reads `GEMINI.md`, which loads `AGENTS.md`.

### Other coding AIs (Windsurf, Cline, Aider, Zed, Jules…)

Open the `map-templates` folder as your project or workspace. Most read `AGENTS.md` by
themselves. If yours doesn't, start with: *"Read AGENTS.md first."*

### AI chats without folder access (ChatGPT, Claude.ai, Gemini)

These can't open the folder, so use the template's built-in tab instead:
1. Open the template's `index.html` and go to **✎ Edit → 🤖 Use your AI**.
2. Write what you want and press **Copy the request**.
3. Paste it into the chat. Paste the chat's answer back into the tab and press **Apply**.

To change the code itself in a chat, upload the template folder's `AGENTS.md` and the file to
change (for example `app.js` or `style.css`), ask, then save the file it gives back into the folder.

---

## Step 3: ask

Say what you want in plain words. Some starters:

**Fill it with your information**
> In the discover map, replace the example places with 15 well-known cafés in Chiang Mai.
> Use real positions, make a "Coffee" category, and use brown colours.

> Turn the live dashboard into a Thai and English flood dashboard for Hat Yai, with layers for
> flooding, closed roads and shelters, and Hat Yai's emergency numbers.

**Change how it looks or works**
> On desktop, show the list beside the map instead of below it.

> Add a phone number to each place, show it on the card, and add it to the editor.

**Turn on Mapbox (discover map)**
> Set up Mapbox with this public token: pk.… and use the satellite style at night.
> (Get the token first: [discover-map-template/README.md → Use Mapbox](discover-map-template/README.md#use-mapbox-optional-like-the-jurrgun-map).)

**Put it online**
> Publish the discover map on GitHub Pages from my repository.

## Step 4: check and keep it

- Open `index.html` (double-click it, or ask the AI to open it) and look at the result.
- If you used the on-page editor before, press **✎ Edit → Save / load → Undo all browser
  edits** once, so the page reads the AI's new file and not your browser's old edits.
- Check what the AI added, especially map positions, phone numbers, prices and opening hours.
- Keep the changes: with git, ask the AI to "commit and push". With a cloud AI, merge its pull request.
