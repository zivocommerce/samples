# seo-pages

Admin step 2 · [Editable JSON](../../templates/seo-pages/data.json) · [Schema](../../schemas/seo-pages.schema.json) · [Demo](../../examples/zivo/seo-pages/)

Place `data.json` under `seo-pages/`. Include the root [manifest](../../templates/seo-pages/official-pack.json). See [field conventions](README.md#reading-the-tables).

Allowed page keys: home, products, categories, brands, tags, blog, search, cart, checkout, orders, profile, wishlist, login, notfound. Supply at least one enabled language. Import replaces the serialized overrides, so include every override you plan to retain. Entity SEO belongs in its own pack.

## Fields

| Field | Type or choices | Presence | Meaning |
| --- | --- | --- | --- |
| `pages` | map of languages | Required | Map from page key to language entries. |

## Languages

| Field | Type or choices | Presence | Meaning |
| --- | --- | --- | --- |
| `pages.*.*.title` | string | Optional | Page title. The demo identifies ZivoCommerce explicitly. Use `{siteName}` to insert the configured store name. |
| `pages.*.*.description` | string | Optional | Meta description. |

## Source check

`src/app/[locale]/admin/system/components/SeoPagesImportSection.tsx` · `src/config/seoPages.ts`
