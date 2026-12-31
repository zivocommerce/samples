# tags

Admin step 5 · [Editable JSON](../../templates/tags/data.json) · [Schema](../../schemas/tags.schema.json) · [Demo](../../examples/zivo/tags/)

Place `data.json` under `tags/`. Include the root [manifest](../../templates/tags/official-pack.json). See [field conventions](README.md#reading-the-tables).

Existing slugs keep their settings. Missing translations can be filled. Turn on **Update existing records** to rewrite matching tags. Refer to tag slugs in productData.tagSlugs.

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
| `[].color` | string | Optional | Display color, for example #384650. |

## Source check

`src/app/[locale]/admin/system/components/TagImportSection.tsx`
