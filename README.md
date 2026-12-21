# myvizionstudio.com

The website for **MyVizionStudio** — the studio name over the whole Vizion family: BookVizion, VizionPress, WavWorkz and DigitalStudioz.

Baked static site: a single `index.html` with inline CSS/JS (Google Fonts the only external dependency) plus `assets/`. No build pipeline — edit the file, deploy the file.

**Live:** https://myvizionstudio.com (Hostinger, `~/domains/myvizionstudio.com/public_html`)

## Layout

- `index.html` — the whole site
- `assets/desk.jpg` — the publisher's-desk hero art (shared with VizionPress — same family desk)
- `assets/bookvizion.jpg` — BookVizion splash art (family card)
- `assets/mixer.jpg` — the WavWorkz golden mixing desk (family card)
- `assets/dsz.jpg` — DigitalStudioz hero art (family card)
- `assets/mark.jpg`, `assets/mark-512.png`, `assets/icon-180.png`, `assets/favicon.png` — the gold-V monogram

## Notes

- v1 built 2026-12-20, replacing an old WordPress install (full backup — files.tar.gz + db.sql — kept server-side at `~/backups/myvizionstudio-wp-2026-12-20/`).
- Design borrows the best of the family's sites: VizionPress's night-desk hero, twinkles, marquee, CSS book shelf and aurora-gold buttons; WavWorkz's art-card grid pattern.
- The contact form is front-end only for now; the page points readers to digitalstudioz822@gmail.com.
