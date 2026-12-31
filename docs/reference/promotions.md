# promotions

Admin step 14 · [Editable JSON](../../templates/promotions/data.json) · [Schema](../../schemas/promotions.schema.json) · [Demo](../../examples/zivo/promotions/)

Place `data.json` under `promotions/`. Include the root [manifest](../../templates/promotions/official-pack.json). See [field conventions](README.md#reading-the-tables).

ORDER_THRESHOLD requires discountValue and minOrderAmount. Set the top-level discountType to ITEM_RULES for item campaigns so the app dry run accepts them. ITEM_PERCENTAGE requires slug, nonempty productSlugs and variantRules. For example, use product:desk-mouse with {"discountType":"PERCENTAGE","discountValue":10}. Item offers match by slug, thresholds by localized name. Reimports fill missing names. Turn on **Update existing records** to rewrite matching campaigns. Unknown targets are filtered. A targeted campaign with no matching products is skipped. An explicit date pair overrides offsets. End must follow start.

## Fields

| Field | Type or choices | Presence | Meaning |
| --- | --- | --- | --- |
| `[].name` | map of string | Required | Localized names keyed by language. Include English for the sample checker. |
| `[].slug` | string | Conditional | Unique item offer slug. special-offers is reserved. |
| `[].promotionType` | `ITEM_PERCENTAGE`, `ORDER_THRESHOLD` | Required | Choose a rule campaign or an order discount. |
| `[].discountType` | `FIXED_AMOUNT`, `PERCENTAGE`, `ITEM_RULES` | Conditional | Use ITEM_RULES for item campaigns. Thresholds default to PERCENTAGE. |
| `[].discountValue` | number | Conditional | Threshold discount. Percentage cannot exceed 100. |
| `[].minOrderAmount` | number | Conditional | Positive qualifying order amount. |
| `[].variantRules` | map of object | Conditional | Map keyed by product:`<slug>` or an existing variant ID, not a SKU. |
| `[].variantRules.*.discountType` | `PERCENTAGE`, `FIXED_PRICE`, `FIXED_AMOUNT` | Required | Per-target calculation. |
| `[].variantRules.*.discountValue` | number | Required | Positive value. Percentages must be below 100. |
| `[].productSlugs` | array of string | Conditional | Required for item offers. Empty means storewide for threshold offers. |
| `[].startDate` | string | Conditional | Explicit start. Provide both dates together. |
| `[].endDate` | string | Conditional | Explicit end, later than start. |
| `[].startOffsetDays` | number | Default `-1` | Days from import if dates are omitted. |
| `[].endOffsetDays` | number | Default `180` | Days from import if dates are omitted. |
| `[].priority` | integer | Default `0` | Campaign priority. |
| `[].isActive` | boolean | Default `true` | Enable the record on creation. |

## Source check

`src/app/[locale]/admin/system/components/PromotionImportSection.tsx` · `src/lib/admin/promotionImport.ts` · `src/lib/admin/promotionSlug.ts` · `migrations/20261228170922_create_tables.sql`
