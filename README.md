# Yassine Brahimi, portfolio

Static bilingual (English / Arabic, RTL) portfolio. One `index.html` with embedded fonts (Cinzel, Amiri, SIL Open Font License), plus `img/` (stickers, rug pattern), `g1/ g2/ g3/` (full-size gallery images) and `t1/ t2/ t3/` (thumbnails), each folder under 49 images. No build step, no dependencies.

## Deploy
1. Create a GitHub repository and push this folder (the files must sit at the repository root).
2. In Vercel: Add New > Project > import the repository. Framework preset: **Other**. Leave build command and output directory empty.
3. Deploy. Every push to the main branch redeploys.

Local preview: `python3 -m http.server 8000` then open http://localhost:8000
