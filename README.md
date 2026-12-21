# myvizionstudio.com

The website for **MyVizionStudio — The Test Ground**: the umbrella playground for JonBeatz, DigitalStudioz, BookVizion and reWavz. A side entity with no clients and no deadlines, where the best designs, effects and UI/UX ideas get tried, broken, and dialed in before graduating to the real sites.

Baked static site: a single `index.html` with inline CSS/JS (Google Fonts the only external dependency) plus `assets/`. No build pipeline — edit the file, deploy the file.

**Live:** https://myvizionstudio.com (Hostinger, `~/domains/myvizionstudio.com/public_html`)

## Layout

- `index.html` — the whole site
- `assets/hero.jpg` — original generated art: a dark design playground of floating glass panels and wireframes (crimson neon, no books — this is not a book site)
- `assets/logo-*.png` — the **Layers V logo** (Jon's pick from 6 candidates, 2026-12-20): frosted glass layers with a red V on the middle layer + selection handles; `logo-lockup.png` is the full horizontal lockup (mark + treated wordmark + tagline, transparent, rendered from `lockup.html`). The wordmark treatment: My/Studio in light 500 weight, Vizion bold accent, tagline with accent-square bullet.

## What's being tested on the page (v2, 2026-12-20)

- Interactive dot-grid canvas in the hero (dots light up and lift around the cursor)
- Floating 3D selection panels in the hero that tilt with the pointer; parallax hero art
- Sticky stacking bench cards (one per brand) that scale/dim as they pile up
- **The Turntable** — a 3D ring carousel (Layout / Motion / Color / Type / Sound / Delight) rotated by scroll
- **The Playground** — live controls: accent picker (Crimson / Gold / Bolt) re-skins the whole page via CSS variables; layout-grid overlay toggle; motion toggle; a 3D-tilting specimen card
- Scroll progress bar, marquee, reveal-on-scroll throughout; `prefers-reduced-motion` respected

## History

- v2 (2026-12-20, later same day) replaced v1 at Jon's direction: v1 was a gold "family porch" that cloned the VizionPress look and led with book imagery — wrong brief. v2 is its own thing: crimson, Space Grotesk, generated playground art, heavy scroll/3D interactivity in the spirit of the early VaderLabz tests.
- v1 replaced an old WordPress install. **Backup:** server-side `~/backups/myvizionstudio-wp-2026-12-20/` — files.tar.gz (85 MB, gzip-verified) + db.sql (310 KB, 22 tables; the first dump was lost when its SSH session dropped and was re-taken clean minutes before the wipe).
- **Serving quirk:** the domain rides Hostinger's parking-front (public A records are parking anycast IPs, not the server), which can serve a stale cached copy of the bare `/` URL after a deploy while new/cache-busted URLs serve fresh content immediately — a cache-expiry wait, not a deploy problem (verify at origin via SSH + md5, or add `?v=N`).
