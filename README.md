# Fuzool Art Gallery

A static site: one `index.html` plus the `art/` folder (artwork in `art/hq/`, hover tracks in `art/audio/`). No build step.

## Put it live on Vercel

**Option A, drag and drop**
1. Go to vercel.com, sign in, click **Add New → Project**.
2. Choose to deploy without Git (or run `npx vercel` in this folder, see below) and upload this whole folder.
3. Framework preset: **Other**. Leave build command and output directory empty.
4. Deploy. Your site is at `your-project.vercel.app`.

**Option B, terminal**
```
cd fuzool-art-gallery
npx vercel        # first time: answer the questions, framework = Other
npx vercel --prod # publish the live version
```

**Option C, GitHub**
Push this folder to a GitHub repo, then import the repo in Vercel (framework: Other, no build command). Every push updates the site.

## Editing
- Collections, pieces and text live in the `C` array near the top of the script in `index.html`.
- READ ME articles are in the `WIKI` object; the About page is plain HTML in the `#about` section.
- To add artwork, export a large `name.webp` and a medium `name_m.webp` into `art/hq/` and point a piece's `img` at `name`.
