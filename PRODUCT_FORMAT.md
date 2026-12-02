# Product JSON format

One file per product in `products/`, named `YYYY-MM-DD-<slug>.json`.
The site's "HOGH Product Sync" WPCode snippet checks this folder hourly and creates each new file as a
DRAFT WooCommerce product. It never publishes and never sets price, stock, sizes, condition or photos:
the owner adds those and publishes manually.

```json
{
  "name": "Product name as shown in the shop",
  "slug": "permalink-matching-the-focus-keyword",
  "category": ["Existing WooCommerce category name"],
  "tags": ["tag one", "tag two"],
  "focus_keyword": "main keyword",
  "meta_title": "SEO title, under 60 chars, keyword first",
  "meta_description": "SEO description, 140-160 chars, includes keyword",
  "short_description": "<p>2-3 sentences with the keyword.</p>",
  "description": "<p>Full product description HTML in the HOGH product template...</p>",
  "image_alts": ["Main image alt", "Close-up alt", "In-use alt"]
}
```

- `category` is optional and must match an existing product category name exactly; unknown names are skipped (no new categories are created).
- `image_alts` are applied when the owner saves the draft after adding photos: main image gets the first, gallery images the next, and only empty alts are filled. They also show in a side box on the product edit screen.
- Put three image markers in `description`: `<!--hogh-product-image-->` after the second paragraph, `<!--hogh-product-image-2-->` after the Benefits list, `<!--hogh-product-image-3-->` before the Hikes CTA. When the owner saves with a main photo and 2 gallery photos, they become those photos (main, gallery 1, gallery 2), giving Rank Math the 4+ images it needs for full image points. Markers stay invisible until their photo exists.
- If a product with the same slug already exists (any status, including trash), the file is skipped.
- Content rules are in `PRODUCT_TEMPLATE.md`.

## Update an existing product (needs the Dec 2026 version of the snippet)

Add `"update_slug": "<existing-product-permalink>"` (and set `slug` to the same value as a safety net) to rewrite
that product in place. Description, short description, Rank Math fields, tags and image alts are replaced
(only empty or "Image N" alts are overwritten). URL, status, price, stock, sizes, photos and attributes stay as they are.
Image markers are swapped for the product's existing photos straight away. The old description is kept in
`_hogh_prev_description` and under Revisions. Filename: `products/YYYY-MM-DD-update-<slug>.json`.

Optional: `"update_id": 1478` finds the product by ID instead of permalink (use it for products whose URL has odd characters),
and `"new_slug": "plain-ascii-slug"` changes the permalink (WordPress keeps the old slug and redirects the old URL).
`name` renames the product (plain product name only).

## Update a product category

```json
{
  "update_category": "existing-category-slug",
  "focus_keyword": "...",
  "meta_title": "...",
  "meta_description": "...",
  "description": "<p>Category intro HTML shown above the products...</p>"
}
```
Only the description and Rank Math fields change (and `name`, if given). The old description is kept in the
term meta `_hogh_prev_description`. Filename: `products/YYYY-MM-DD-category-<slug>.json`.
