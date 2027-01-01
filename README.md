# x1rvin-media-photography

Standalone **Media & Photography** archive for **Sharvin Tejasvi**'s portfolio — a color-grading vectorscope browser featuring **17 self-hosted photographs** from [`@sharvin.clicks`](https://www.instagram.com/sharvin.clicks/) alongside video and creative edits (**41 frames** total).

- **Live site:** https://szg-zone.github.io/x1rvin-media-photography/
- **Main portfolio:** https://szg-zone.github.io/x1rvin/

## Highlights

- **Interactive colour wheel (`#scope`):** Drag or use keyboard controls to pick hue, saturation, and color temperature (`CCT` in Kelvin) and rank the archive by palette proximity.
- **Brand hex matcher:** Enter any `#hex` color to snap the wheel and inspect match percentages across the grid.
- **Self-hosted `@sharvin.clicks` WebPs:** Stored locally in `assets/media-clicks/` so client-side color sampling and lightbox analysis run without CORS errors or expiring CDN links.
- **Lightbox inspector:** Displays full frame metadata, match percentage, description, and original links.

## Structure

```text
.
├── .nojekyll               # Serve static files directly on GitHub Pages
├── assets/media-clicks/    # 17 self-hosted WebP photographs from @sharvin.clicks
├── data.js                 # Shared media dataset
├── favicon.svg             # Site icon
├── index.html              # Vectorscope wheel, grid, dock, and lightbox
├── thumbs/                 # Shared thumbnail assets (44 files)
└── vendor/                 # Vendored Flip and GSAP
```

## Local Preview

```bash
python -m http.server 4185
```

Open `http://127.0.0.1:4185` in your browser. *(Must be served over HTTP so canvas pixel sampling is allowed.)*

## Deployment

Hosted as a static GitHub Pages site from the `main` branch (`szg-zone/x1rvin-media-photography`).
