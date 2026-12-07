# Beyond Quality — LP

Landing page for European retail buyers: sourcing from Japanese food
factories (matching, sampling, production/QC, export logistics).

Plain static HTML — no build step, no dependencies. Deploy the repository
root as-is to any static host.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole page: markup and styles |
| `item-sauce.webp` / `item-wasabi.webp` / `item-kinako.webp` | Product photos from the previous version (unused) |
| `favicon.svg` | Tab icon |

## Page structure

Hero → fact strip → **Why us** (4 strengths) → **Categories** (4) →
**Process** (5 steps) → **Pricing** (traditional vs Beyond Quality) →
Learn more / Related reading → **FAQ** → Contact.

No scripts. The FAQ uses native `<details>`.

## Editing

- **CTA link** — the enquiry buttons point at `https://tally.so/r/aQkq2E`.
  Search `tally.so` in `index.html` to change it.
- **Figures** — the fee is a flat 15% (why us, pricing, FAQ). The 48 hours,
  step durations, traditional-sourcing costs and 30–40% margin were adapted
  from a reference page; update them in place if they change.
- **Icons and illustrations** — inline SVG. The 24px icons are `<symbol>`s
  in the sprite at the top of `<body>` (`#i-…`); the factory → ship → store
  illustration is `#il-route`, used in the hero and the closing block.
- **Photos** — the `.webp` item photos are no longer used by the page.

## Layout

Each section carries its own `<style>` block just above its markup.
Two-column splits stack at 900px; grids collapse at 820px / 1000px / 560px.
