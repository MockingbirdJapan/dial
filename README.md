# Dial

A single-file personal planning app with three tools in one: a typewriter writing environment, a visual mindmap, and a clock-face time planner. No backend, no accounts, no dependencies to install — everything runs in the browser and saves locally.

---

## Tools

### Capture
A distraction-free typewriter editor. Text stays centred on the active line as you type. Lines above and below fade out so your focus stays on the current thought.

- Word count, character count, reading time in the status bar
- Session timer
- Word goal with a progress bar
- Font size slider (12–24px)
- Voice dictation (Chrome/Edge, uses the Web Speech API)
- Export to `.md`
- `⛶` focus button hides everything except the writing surface
- `⌘K` opens the toolbar · `⌘⇧M` toggles mic · `⌘+/-` adjusts font size

### Mindmap
A canvas-based node map for brainstorming and planning.

- Click a node to select, double-click to rename, drag to reposition
- `Enter` adds a sibling node · `Tab` adds a child node · `F2` renames
- `Del` deletes a node and all its children
- `⌘Z` undo · `⌘\` toggles the outline panel
- Outline panel on the left mirrors the map structure and is fully editable
- Export to `.md` (nested bullet list)
- `⛶` focus button hides the outline, toolbar, and rails

### Dial
A 12-hour clock face for visualising your day as time blocks ("chunks").

- Chunks are arcs on the clock — drag labels to reposition, drag arcs to move
- Inside/outside label modes · info overlay toggle (`···` button)
- Daily and weekly views
- Templates: save a day's chunks and reapply on any day
- Recurring chunks repeat across all days
- `⌘Z` undo · `N` new chunk · `T` today · `←/→` navigate days · `W` toggle week view · `F` fit · `⛶` focus mode
- Export to `.ics` for import into any calendar app

---

## Data & Privacy

Everything is stored in your browser's `localStorage`. Nothing is sent anywhere.

| Key | Contents |
|-----|----------|
| `pd8` | Dial chunks, pan/zoom state |
| `pd8tmpl` | Dial day templates |
| `pd8ui` | Dial UI preferences (label mode, info toggle) |
| `pd3_mm` | Mindmap nodes and layout |
| `pd5_cap` | Capture text, font size, word goal |

To back up your data: open the browser console and run `JSON.stringify(localStorage)`, then save the output. To restore: paste the JSON back with `Object.assign(localStorage, JSON.parse(...))`.

---

## Deployment

Dial is a single HTML file (`dial_merged.html`). It works by opening it directly in a browser, or hosted on any static file host — GitHub Pages, Netlify, Cloudflare Pages, etc.

### GitHub Pages (recommended)

See **Setup** below for step-by-step instructions on creating a new repository and enabling GitHub Pages.

---

## Setup: New GitHub Repository

### What you need
- A [GitHub](https://github.com) account
- Git installed on your machine, **or** you can use the GitHub web interface entirely

---

### Option A — GitHub web interface (no Git required)

1. **Create the repository**
   - Go to [github.com/new](https://github.com/new)
   - Repository name: `dial` (or anything you like)
   - Set visibility to **Public** (required for free GitHub Pages)
   - Leave "Add a README" unchecked — you'll upload your own files
   - Click **Create repository**

2. **Upload the files**
   - On the empty repository page, click **uploading an existing file**
   - Drag and drop `dial_merged.html` and `README.md` into the upload area
   - At the bottom, write a commit message like `Initial upload` and click **Commit changes**

3. **Rename the HTML file to `index.html`**
   - Click on `dial_merged.html` in the file list
   - Click the pencil icon (Edit)
   - At the top, change the filename from `dial_merged.html` to `index.html`
   - Click **Commit changes**

4. **Enable GitHub Pages**
   - Go to **Settings** → **Pages** (in the left sidebar)
   - Under "Source", select **Deploy from a branch**
   - Branch: `main` · Folder: `/ (root)`
   - Click **Save**

5. **Access your app**
   - After ~60 seconds, your app is live at:
     ```
     https://YOUR-USERNAME.github.io/dial/
     ```
   - GitHub will show the URL in the Pages settings once it's ready

---

### Option B — Git command line

```bash
# 1. Create a new folder and initialise git
mkdir dial && cd dial

# 2. Copy your files in
cp /path/to/dial_merged.html ./index.html
cp /path/to/README.md ./README.md

# 3. Initialise and make the first commit
git init
git add .
git commit -m "Initial commit"

# 4. Create the repo on GitHub (go to github.com/new, don't initialise with README)
# Then connect your local repo to it:
git remote add origin https://github.com/YOUR-USERNAME/dial.git
git branch -M main
git push -u origin main

# 5. Enable GitHub Pages
# Go to: github.com/YOUR-USERNAME/dial/settings/pages
# Source: Deploy from a branch → main → / (root) → Save
```

Your app will be live at `https://YOUR-USERNAME.github.io/dial/` within a minute.

---

### Updating the app

After making changes to `index.html`, push the update:

```bash
git add index.html
git commit -m "Update"
git push
```

GitHub Pages redeploys automatically on every push. Changes are usually live within 30–60 seconds.

---

### Using an existing `github.io` repo

If you already have a `YOUR-USERNAME.github.io` repository (a user-level Pages site), you can either:

- Add the file as `dial/index.html` inside that repo — it will be accessible at `YOUR-USERNAME.github.io/dial/`
- Or create a separate repo as described above — each repo gets its own Pages URL

---

## Notes

- **localStorage is per-origin** — if you access the app from `file://` locally and also from the GitHub Pages URL, they will have separate data. Pick one as your primary.
- **No cross-device sync** — data lives in the browser where you use the app. To move data between devices, use the export features (`.md`, `.ics`) or copy the `localStorage` JSON manually.
- **Offline** — after the first load, the app works offline. The only external requests are the Google Fonts stylesheet on load; if you're offline these fall back to system serif/sans fonts.
