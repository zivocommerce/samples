# categories

Admin step 4 · [Editable JSON](../../templates/categories/data.json) · [Schema](../../schemas/categories.schema.json) · [Demo](../../examples/zivo/categories/)

Place `data.json` under `categories/`. Include the root [manifest](../../templates/categories/official-pack.json). See [field conventions](README.md#reading-the-tables).

Existing slugs keep their settings. Missing translations can be filled. Turn on **Update existing records** to rewrite matching categories, including images. Place parents before children. A product category and a brand category are separate records.

## Fields

| Field | Type or choices | Presence | Meaning |
| --- | --- | --- | --- |
| `[].slug` | string | Required | Stable key. Keep it unique within this collection. |
| `[].name` | map of string | Required | Localized names keyed by language. Include English for the sample checker. |
| `[].description` | map of string | Optional | Localized description. |
| `[].sortOrder` | integer | Default `0` | Display order. |
| `[].isActive` | boolean | Default `true` | Enable the record on creation. |
| `[].seoTitle` | map of string | Optional | Localized search titles. |
| `[].seoDescription` | map of string | Optional | Localized search summaries. |
| `[].image` | string | Optional | Filename in the pack’s img/ folder. |
| `[].parentSlug` | string or null | Optional | Existing parent category slug. Omit for a root. |
| `[].returnPolicy` | `STANDARD`, `NOT_RETURNABLE` | Default `"STANDARD"` | Only NOT_RETURNABLE overrides the standard policy. |
| `[].fullPath` | string | Ignored | Legacy sample metadata. Import uses the slug instead. |

## Source check

`src/app/[locale]/admin/system/components/CategoryImportSection.tsx`
