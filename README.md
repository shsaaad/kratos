# KRATOS — portfolio

Static site. No build step, no dependencies.

## Deploy to Vercel

**Easiest — drag and drop**
1. Go to https://vercel.com/new
2. Drag this whole folder onto the page
3. Framework preset: **Other**. Leave build command and output directory empty.
4. Deploy.

**Or from a terminal**
```bash
npm i -g vercel
cd kratos-portfolio
vercel          # preview URL
vercel --prod   # production URL
```

**Or via GitHub**
Push this folder to a repo, then Vercel → Add New → Project → import it.

## Files
- `index.html` — the whole site (markup, CSS and JS inline)
- `assets/kratos-cut.webp` — cut-out portrait
- `assets/lilita.woff2`, `assets/baloo.woff2` — self-hosted fonts
- `vercel.json` — clean URLs + one-year cache on assets

## Before you go live
- Replace the five placeholder projects (02–06) and their SVG artwork
- `hello@kratos.design` → your real address
- Check the 48 / 19 / 7 / 100% figures in the Studio section
