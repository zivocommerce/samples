# shipping-templates

Admin step 9 · [Editable JSON](../../templates/shipping-templates/data.json) · [Schema](../../schemas/shipping-templates.schema.json) · [Demo](../../examples/zivo/shipping-templates/)

Place `data.json` under `shipping-templates/`. Include the root [manifest](../../templates/shipping-templates/official-pack.json). See [field conventions](README.md#reading-the-tables).

Import after products. Matching template names reuse existing rates but can still assign SKUs. Turn on **Update existing records** to rewrite matching rates and pickup points. The schema requires a usable config for portability, even for a previously created template. Confirm rates and assignments after loading.

## Fields

| Field | Type or choices | Presence | Meaning |
| --- | --- | --- | --- |
| `templates` | array of object | Required | Use [] for pickup only. |
| `templates[].name` | string | Required | Template name used for matching. |
| `templates[].description` | string | Optional | Shipping method notes. |
| `templates[].type` | `fixed`, `quantity_based`, `weight` | Default `"fixed"` | Calculation method. |
| `templates[].isActive` | boolean | Default `true` | Enable the record on creation. |
| `templates[].skus` | array of string | Optional | Existing variant SKUs. Whitespace and duplicates are removed. |
| `templates[].config` | map of object | Required | Country code or default to region. Required for new templates. |
| `templates[].config.*.options` | array of object | Required | Available services for this region. |
| `templates[].config.*.options[].name` | string | Optional | Carrier or service name. Missing names fall back to the first carrier. |
| `templates[].config.*.options[].basePrice` | number | Required | Base fee. |
| `templates[].config.*.options[].perItemPrice` | number | Required | Incremental item fee. |
| `templates[].config.*.options[].estimatedDays` | integer | Optional | Delivery estimate in days. Known carriers can supply a default. |
| `templates[].config.*.options[].freeShippingQty` | integer or null | Optional | Quantity threshold or null. |
| `templates[].config.*.options[].freeShippingAmount` | number or null | Optional | Order amount threshold or null. |
| `pickupEnabled` | boolean | Optional | Only true changes the global switch. False does not disable existing pickup. |
| `pickupPoints` | array of object | Optional | Pickup locations. Duplicate code or name/address/country combinations are skipped. |
| `pickupPoints[].name` | string | Required | Location name. |
| `pickupPoints[].code` | string | Optional | Optional duplicate key. |
| `pickupPoints[].phone` | string | Optional | Contact number. |
| `pickupPoints[].country` | string | Required | Country code, uppercased. |
| `pickupPoints[].province` | string | Optional | Province or state. |
| `pickupPoints[].city` | string | Optional | City. |
| `pickupPoints[].district` | string | Optional | District. |
| `pickupPoints[].addressLine1` | string | Required | Street address. |
| `pickupPoints[].addressLine2` | string | Optional | Additional address. |
| `pickupPoints[].postalCode` | string | Optional | Postal code including leading zeros. |
| `pickupPoints[].businessHours` | string | Optional | Opening times. |
| `pickupPoints[].instructions` | string | Optional | Collection instructions. |
| `pickupPoints[].isActive` | boolean | Default `true` | Enable the record on creation. |
| `pickupPoints[].sortOrder` | integer | Optional | Defaults to the zero-based position. |

## Source check

`src/app/[locale]/admin/system/components/ShippingTemplateImportSection.tsx` · `src/lib/admin/parseOfficialShippingPack.ts` · `src/config/shippingTemplatePresets.ts`
