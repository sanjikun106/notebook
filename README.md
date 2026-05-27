# Slate

A no-login pocket notebook. Notes sync across devices via a private code — powered by [JSON Blob](https://jsonblob.com) storage.

**Live demo:** after you enable GitHub Pages, your site will be at:

- `https://<username>.github.io/Notebook/` (project site, if the repo is named `Notebook`)
- or `https://<username>.github.io/` (user site, if this repo is `<username>.github.io`)

## Deploy on GitHub Pages

### Option A — GitHub Actions (recommended)

1. Push this repo to GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **GitHub Actions**.
4. Push to `main` (or merge a PR). The workflow in `.github/workflows/pages.yml` publishes the site automatically.

### Option B — Deploy from branch

1. Push to GitHub.
2. **Settings → Pages → Build and deployment**
3. Source: **Deploy from a branch**
4. Branch: `main`, folder: **`/ (root)`**
5. Save. Wait 1–2 minutes for the site to go live.

### Project site base path

If your URL is `https://you.github.io/Notebook/` (repo name in the path), either:

- Leave auto-detection on (default) — Slate reads the path from the browser, or
- Set the base explicitly in `index.html`:

```html
<meta name="slate-base" content="/Notebook">
```

Replace `Notebook` with your repository name.

## Local preview

```bash
cd Notebook
python3 -m http.server 8080
```

Open `http://localhost:8080` — storage API calls require network access.

## How it works

1. **Create** — Slate stores your notebook JSON on jsonblob.com and gives you a unique code.
2. **Sync** — Edits auto-save; other devices poll for updates every ~10s.
3. **Open elsewhere** — Use the code or the share link (`#your-code` in the URL).

Anyone with your code can read the notebook. Do not store passwords or sensitive data.

## Features

- Auto-save with retry and offline awareness
- Search notes
- Export / import JSON backup
- Dark mode (auto / light / dark)
- Mobile-friendly editor
- Keyboard shortcuts: `⌘/Ctrl+N` new note, `⌘/Ctrl+S` save

## License

MIT — use freely.
