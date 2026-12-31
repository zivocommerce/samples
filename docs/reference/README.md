# Import field reference

Checked against ZivoCommerce revision `ccc739a`. Each page names the relevant files in the application repository. Start with the [import guide](../import-guide.md).

| Step | Fields and behavior | Template | Contract |
| --- | --- | --- | --- |
| 1 | [site-settings](site-settings.md) | [JSON](../../templates/site-settings/data.json) | [Schema](../../schemas/site-settings.schema.json) |
| 2 | [seo-pages](seo-pages.md) | [JSON](../../templates/seo-pages/data.json) | [Schema](../../schemas/seo-pages.schema.json) |
| 3 | [brandCategories](brandCategories.md) | [JSON](../../templates/brandCategories/data.json) | [Schema](../../schemas/brandCategories.schema.json) |
| 4 | [categories](categories.md) | [JSON](../../templates/categories/data.json) | [Schema](../../schemas/categories.schema.json) |
| 5 | [tags](tags.md) | [JSON](../../templates/tags/data.json) | [Schema](../../schemas/tags.schema.json) |
| 6 | [brandsData](brandsData.md) | [JSON](../../templates/brandsData/sample-studio/data.json) | [Schema](../../schemas/brandsData.schema.json) |
| 7 | [menus](menus.md) | [JSON](../../templates/menus/data.json) | [Schema](../../schemas/menus.schema.json) |
| 8 | [productData](productData.md) | [JSON](../../templates/productData/desk-mouse/data.json) | [Schema](../../schemas/productData.schema.json) |
| 9 | [shipping-templates](shipping-templates.md) | [JSON](../../templates/shipping-templates/data.json) | [Schema](../../schemas/shipping-templates.schema.json) |
| 10 | [blogCategories](blogCategories.md) | [JSON](../../templates/blogCategories/data.json) | [Schema](../../schemas/blogCategories.schema.json) |
| 11 | [blogPosts](blogPosts.md) | [JSON](../../templates/blogPosts/desk-guide/data_en.json) | [Schema](../../schemas/blogPosts.schema.json) |
| 12 | [carousel](carousel.md) | [JSON](../../templates/carousel/data.json) | [Schema](../../schemas/carousel.schema.json) |
| 13 | [layout](layout.md) | [JSON](../../templates/layout/data.json) | [Schema](../../schemas/layout.schema.json) |
| 14 | [promotions](promotions.md) | [JSON](../../templates/promotions/data.json) | [Schema](../../schemas/promotions.schema.json) |

Product details and journal articles also follow the [HTML rules](html.md): allowed theme classes, and no inline styles or custom `id` attributes.

## Reading the tables

All packs require [official-pack.json](../../schemas/official-pack.schema.json) at the selected root. Set the integer `schemaVersion` to 1, `pack` to the exact directory name and `theme` to the storefront's configured import theme (here `zivo`). Check these against `src/utils/validateOfficialPack.ts`.

- Required means required in this authoring profile when the containing object exists. Optional fields can be omitted. Conditional fields depend on the selected mode. Defaults describe behavior on creation. Ignored fields are retained for compatibility with existing files.
- `[]` identifies an array item. `*` represents one map key. Localized maps use installed language codes such as `en`. For the sample dry run include an English name and supply translations for every target language. Timestamps use ISO 8601 with timezone.
- The self-contained JSON Schemas use Draft 7. Validate each manifest separately and each data file against its pack schema. They favor portable inputs over every permissive runtime fallback. Unknown fields are rejected to catch typos. The schemas do not apply defaults or test uniqueness across files, enabled languages, assets, HTML policy, currency matches, existing records or chronological order.
- The app's `src/lib/admin/officialPackDryRun.ts` checks additional relationships. Pass the theme root, expectedTheme set to zivo, contentLangs set to the intended languages and isSamplePack explicitly set to true for these nested examples. Verify in a development store before using live data.
