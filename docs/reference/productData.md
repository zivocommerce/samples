# productData

Admin step 8 · [Editable JSON](../../templates/productData/desk-mouse/data.json) · [Schema](../../schemas/productData.schema.json) · [Demo](../../examples/zivo/productData/)

Place `<product>/data.json` under `productData/`. Include the root [manifest](../../templates/productData/official-pack.json). See [field conventions](README.md#reading-the-tables).

Review each SKU and keep filenames case-sensitive. The importer generates image keys and activates new variants. For EXTERNAL set a usable HTTP(S) destination on every variant. For DIGITAL configure delivery separately. Import shipping later by SKU if the template does not yet exist. Unknown tags are filtered. A repeated slug fills missing languages without refreshing inventory or prices. Turn on **Update existing records** to rewrite matching products, keep original SKU IDs, and add pack SKUs that the shop does not yet have. Stock on existing SKUs changes only when **Overwrite existing stock with pack values** is also on. The profile requires a priced variant even though the UI can pass an empty price map.

## Fields

| Field | Type or choices | Presence | Meaning |
| --- | --- | --- | --- |
| `slug` | string | Required | Stable key. Keep it unique within this collection. |
| `name` | map of string | Required | Localized names keyed by language. Include English for the sample checker. |
| `description` | map of string | Optional | Localized description. |
| `sortOrder` | integer | Default `0` | Display order. |
| `seoTitle` | map of string | Optional | Localized search titles. |
| `seoDescription` | map of string | Optional | Localized search summaries. |
| `detailContent` | map of string | Optional | Localized product HTML. Use local filenames in img/ or detail/. Follow the [HTML rules](html.md). |
| `brandSlug` | string | Optional | Existing brand slug. |
| `categorySlug` | string | Optional | Existing product category slug. |
| `tagSlugs` | array of string | Optional | Existing tag slugs. |
| `shippingTemplateName` | string | Optional | Exact existing shipping template name. An unknown name resolves to no ID. |
| `fulfillmentType` | `PHYSICAL`, `DIGITAL`, `EXTERNAL` | Default `"PHYSICAL"` | Delivery method. |
| `hasVariants` | boolean | Default `false` | Show variant selection. |
| `variants` | array of object | Required | Include a SKU even for a single-option product. |
| `variants[].sku` | string | Required | Unique variant SKU. Also used by shipping assignments. |
| `variants[].price` | map of decimal number or string | Required | Nonnegative prices by three-letter currency. Include the product currency. |
| `variants[].salePrice` | map of decimal number or string | Optional | An empty map means no offer. A positive amount in the product currency creates a fixed-price offer in the default campaign. |
| `variants[].stock` | integer | Default `0` | Inventory count. |
| `variants[].soldIndividually` | boolean | Default `false` | Limit individual purchases. |
| `variants[].attributes` | map of map of string | Default `{}` | Language to attribute label/value pairs, e.g. {"en":{"Finish":"Black"}}. |
| `variants[].images` | array of string | Optional | Ordered filenames from img/, variants/ or variant/. |
| `variants[].externalLink` | string | Conditional | Required for every EXTERNAL SKU. A bare host is normalized to HTTPS. |
| `isPublished` | boolean | Default `false` | Product visibility. |
| `saleStartAt` | string | Optional | Sale start timestamp with timezone. |
| `specifications` | map of map of string | Optional | Language to specification label/value pairs. |
| `currency` | string | Default `"USD"` | Three-letter currency code. |
| `weight` | number | Optional | Nonnegative shipping weight. |
| `dimensions` | object | Optional | Use length, width and height. The product editor reads those three fields. |
| `dimensions.length` | decimal number or string | Optional | Nonnegative length in the store’s units. |
| `dimensions.width` | decimal number or string | Optional | Nonnegative width in the store’s units. |
| `dimensions.height` | decimal number or string | Optional | Nonnegative height in the store’s units. |
| `dimensions.depth` | decimal number or string | Optional | Accepted for older files. The product editor does not read depth. Prefer length. |

See the [HTML rules](html.md) for supported markup, allowed classes, and the ban on inline styles and custom `id` attributes.

## Source check

`src/app/[locale]/admin/system/components/ProductBatchImportSection.tsx` · `src/lib/admin/updateExistingProductImport.ts` · `src/utils/officialImportHelpers.ts` · `src/config/fulfillment.ts` · `src/lib/admin/saveProductAdmin.ts` · `migrations/20261228170923_create_catalog.sql`
