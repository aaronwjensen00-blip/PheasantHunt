# Pheasant Hunt

A static browser game by Aaron Jensen. Flush pheasants with your dog, shoot with a tap, click, or Spacebar, and try to bag 6 of 8 birds each level.

The playable site lives in `public/`. `Pheasant-Hunt.html` at the repo root is the standalone single-file version. The hosted page is set up for iPhone Safari: a covering viewport, no double-tap zoom on rapid taps, and Web Audio unlocked on the first tap.

## Run locally

You need Node.js 18 or newer. There are no package dependencies to install.

```bash
npm run dev
```

Then open [http://localhost:4173/](http://localhost:4173/). `npm start` and `npm run preview` serve the same `public/` folder.

You can also open `Pheasant-Hunt.html` directly in Safari or Chrome.

## Deploy

This is a static site. Publish the `public/` directory as the web root on any static host (GitHub Pages, Netlify, Cloudflare Pages, nginx, and so on). No build step is required.

On GitHub Pages, either:

- Use a GitHub Actions workflow that uploads `public/`, or
- Copy `public/index.html` to the branch/folder Pages is configured to serve.

The game stores scores in the browser (`localStorage` key `pheasantHuntScores.v1`) and can copy or import them as `PH1:` codes.
