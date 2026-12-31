# brandsData

Admin step 6 · [Editable JSON](../../templates/brandsData/sample-studio/data.json) · [Schema](../../schemas/brandsData.schema.json) · [Demo](../../examples/zivo/brandsData/)

Place `<brand>/data.json` under `brandsData/`. Include the root [manifest](../../templates/brandsData/official-pack.json). See [field conventions](README.md#reading-the-tables).

The folder name supplies a missing slug. Import brandCategories first. A repeat can fill translations and replace the logo. Turn on **Update existing records** to rewrite matching brand copy and settings. Check the logo even if no text changed.

## Fields

| Field | Type or choices | Presence | Meaning |
| --- | --- | --- | --- |
| `slug` | string | Optional | Stable key. Keep it unique within this collection. |
| `name` | map of string | Required | Localized names keyed by language. Include English for the sample checker. |
| `description` | map of string | Optional | Localized description. |
| `sortOrder` | integer | Default `0` | Display order. |
| `isActive` | boolean | Default `true` | Enable the record on creation. |
| `seoTitle` | map of string | Optional | Localized search titles. |
| `seoDescription` | map of string | Optional | Localized search summaries. |
| `logo` | string | Optional | Filename in this brand’s img/ folder. |
| `website` | string | Optional | Optional public brand URL. |
| `categoryNames` | array of string | Optional | English brand category names, not product category slugs. |

## Source check

`src/app/[locale]/admin/system/components/BatchBrandImportSection.tsx` · `src/utils/officialImportHelpers.ts`
