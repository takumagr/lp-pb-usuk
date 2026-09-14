# Beyond Quality — LP

Private brand (PB) landing page for Western retail buyers, built from the
Claude Design prototype `Beyond Quality LP.dc.html`.

Plain static HTML — no build step, no dependencies. Deploy the repository
root as-is to any static host.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole page: markup, styles and the scripts below |
| `item-sauce.webp` / `item-wasabi.webp` / `item-kinako.webp` | Product photos (Fig. 1–3) |
| `favicon.svg` | Tab icon |

## Page structure

Hero → spec strip → **Problem** → **Cases** (accordion) → Items → How we
work → Support → Contact.

## Scripts

Three small behaviours at the bottom of `index.html`:

- **Case accordion** — Case 01 opens by default; each button toggles its
  body and swaps the `+` / `−` mark. Cases open independently.
- **Mobile menu** — the `≡` button appears at 640px and below and opens
  the stacked nav; selecting a link closes it.
- **Sticky CTA** — appears once the hero has scrolled past, and hides
  again as the contact block comes into view.

## Editing

- **CTA link** — the enquiry button points at `https://tally.so/r/aQkq2E`.
  Search `tally.so` in `index.html` to change it.
- **Product specs** — each item's numbers live in its `<dl>` block
  (`Specifications` / `Per case` / `Price` / `Lead time`).
  The current figures are placeholders from the design.
- **Case copy** — each case is an `<article>` with a Problem and a
  Solution paragraph.
- **Photos** — replace the `.webp` files, keeping the same filenames.
  They are rendered with `object-fit: cover` in a 4:5 frame, so a portrait
  crop sits best.

## Layout

Four breakpoints, all in the `<style>` block at the top of `index.html`:
900px (two-column splits stack), 960px (items go 3 → 2 columns), 640px
(nav text links collapse into the `≡` menu), 600px (items go to 1 column;
case bodies and the CTA card stack).
