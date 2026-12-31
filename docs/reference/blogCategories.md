# blogCategories

Admin step 10 · [Editable JSON](../../templates/blogCategories/data.json) · [Schema](../../schemas/blogCategories.schema.json) · [Demo](../../examples/zivo/blogCategories/)

Place `data.json` under `blogCategories/`. Include the root [manifest](../../templates/blogCategories/official-pack.json). See [field conventions](README.md#reading-the-tables).

Existing slugs keep their settings. Missing translations can be filled. Turn on **Update existing records** to rewrite matching blog categories, including images. Refer to this slug from each post. The importer does not read parentSlug.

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
| `[].fullPath` | string | Optional | Defaults to /blog/ followed by the slug. |

## Source check

`src/app/[locale]/admin/system/components/BlogCategoryImportSection.tsx`
