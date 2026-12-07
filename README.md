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
- **Placeholder figures** — the 15% fee is decided. The 48 hours, step
  durations, traditional-sourcing costs and 30–40% margin are placeholders.
  The bar at the top of the page (`.draft`) says so; delete that block once
  the figures are confirmed.
- **Photos** — the `.webp` item photos are no longer used by the page.

## Layout

Each section carries its own `<style>` block just above its markup.
Two-column splits stack at 900px; grids collapse at 820px / 1000px / 560px.
