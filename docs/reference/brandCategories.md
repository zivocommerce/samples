# brandCategories

Admin step 3 · [Editable JSON](../../templates/brandCategories/data.json) · [Schema](../../schemas/brandCategories.schema.json) · [Demo](../../examples/zivo/brandCategories/)

Place `data.json` under `brandCategories/`. Include the root [manifest](../../templates/brandCategories/official-pack.json). See [field conventions](README.md#reading-the-tables).

The name in English (or the first translation at runtime) identifies a group. Import before brands. Reimport fills missing localized fields. Turn on **Update existing records** to rewrite matching groups.

## Fields

| Field | Type or choices | Presence | Meaning |
| --- | --- | --- | --- |
| `[].name` | map of string | Required | Localized names keyed by language. Include English for the sample checker. |
| `[].description` | map of string | Optional | Localized description. |
| `[].sortOrder` | integer | Default `0` | Display order. |
| `[].isActive` | boolean | Default `true` | Enable the record on creation. |

## Source check

`src/app/[locale]/admin/system/components/BrandCategoryImportSection.tsx` · `src/utils/testImportDedup.ts`
