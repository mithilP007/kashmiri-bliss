# Kashmiri Bliss — Website

Single-file website uniting all five Kashmiri Bliss pages in `index.html`:

- **Home** (`#/`) — HD hero with subtle motion (`Pause` / `Play` toggle), harvest process, Mongra saffron feature, page cards, featured quote, Instagram grid
- **Our Farm** (`#/our-farm`) — Twin autoplaying harvest videos, harvest timeline, photo gallery, Bhat family story
- **Purity** (`#/purity`) — Purity promise, lab report section, interactive at-home purity test tabs
- **Reviews** (`#/reviews`) — Social proof stats, featured DM review, review cards, shipping highlights
- **Visit Us** (`#/visit-us`) — Visiting details, `Kadlabal, Pampore, 192121` address & interactive location map, WhatsApp visit request form

## Contact & Location

- **WhatsApp**: `+91 84910 30202` (`https://wa.me/918491030202`)
- **Instagram**: `@kashmiri_pure_saffron`
- **Address**: `Kadlabal, Pampore, 192121, Pulwama, Jammu & Kashmir`

## Running locally

Start a local web server in this folder and open `http://127.0.0.1:4173/`:

```bash
python3 -I -m http.server 4173 --bind 127.0.0.1
```

## Files

- `index.html` — complete standalone website (zero external runtime dependencies)
- `assets/` — images and farm videos referenced by `index.html`
