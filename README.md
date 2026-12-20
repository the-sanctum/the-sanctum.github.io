# Mount Athos — Pre-Order Catalog (static site)

This folder is the deploy folder for the GitHub Pages version of The Sanctum's
Mount Athos pre-order catalog.

- `index.html` — the complete catalog page: all 295 products with photos, SKU,
  English and Greek names, US prices, descriptions, variant options, and stock
  status, in six sections, with live search, filters, and a shopping-list
  feature (add items, quantities, copy/download the list). Fully
  self-contained: no external fonts, scripts, or URLs.
- `assets/img/` — the 295 product photos, referenced by relative path.

## Deploying to GitHub Pages

1. Create a GitHub repository and push the contents of this folder to it
   (keep `index.html` at the repository root).
2. In the repository: Settings → Pages → "Deploy from a branch" → choose the
   main branch and the `/ (root)` folder, then save.
3. GitHub publishes the site at `https://<account>.github.io/<repository>/`.

Ordering note shown on the page: this is a pre-order catalog — customers build
a list on the page and send it to The Sanctum on Facebook or Instagram
(@theathosshelf); payment is by PayPal invoice when the order is placed.
