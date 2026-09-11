# Beyond Quality — LP

Private brand (PB) landing page for Western retail buyers, built from the
Claude Design prototype `Beyond Quality LP.dc.html`.

Plain static HTML — no build step, no dependencies. Deploy the repository
root as-is to any static host.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole page: markup, styles and the sticky-CTA script |
| `item-sauce.webp` / `item-wasabi.webp` / `item-kinako.webp` | Product photos (Fig. 1–3) |
| `favicon.svg` | Tab icon |

## Editing

- **CTA link** — the enquiry button points at `https://tally.so/r/aQkq2E`.
  Search `tally.so` in `index.html` to change it.
- **Product specs** — each item's numbers live in its `<dl>` block
  (`Specifications` / `Per case` / `Price` / `Lead time`).
  The current figures are placeholders from the design.
- **Photos** — replace the `.webp` files, keeping the same filenames.
  They are rendered with `object-fit: cover` in a 4:5 frame, so a portrait
  crop sits best.

## Layout

Breakpoints, all in the `<style>` block at the top of `index.html`:
960px (items go 3 → 2 columns), 900px (two-column sections stack to one
column), 640px (nav text links collapse behind a hamburger menu, sticky-bar
label hides), 600px (items go to 1 column, the "Why us" accordion drops its
number/spacer columns).

## Sections

- **Why us** (`#promise`) — a three-item accordion ("Our Promise of Unique
  Value"). The first item is open by default; toggling is handled by the
  inline script at the bottom of `index.html` (no framework).
- The header collapses into a hamburger menu (`#bq-menu-btn` /
  `#bq-mobile-nav`) below 640px.
