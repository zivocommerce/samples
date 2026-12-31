# menus

Admin step 7 · [Editable JSON](../../templates/menus/data.json) · [Schema](../../schemas/menus.schema.json) · [Demo](../../examples/zivo/menus/)

Place `data.json` under `menus/`. Include the root [manifest](../../templates/menus/official-pack.json). See [field conventions](README.md#reading-the-tables).

Supply a complete tree for each language to replace. Disabled languages are skipped. Record destinations require slug. Promotion, url and external require promotionId, path and url respectively. Fixed destinations need only type. Resolve brand logos after importing brands.

## Fields

| Field | Type or choices | Presence | Meaning |
| --- | --- | --- | --- |
| `itemsByLanguage` | map of array of node | Required | Installed language to ordered menu tree. |

## Node

| Field | Type or choices | Presence | Meaning |
| --- | --- | --- | --- |
| `id` | string | Required | Unique within one language tree. |
| `label` | string | Required | Visible menu text. |
| `imageKey` | string or null | Optional | Image key or brandsData/`<slug>`/img/filename reference. |
| `link` | object | Required | Choose the fields for the destination type. |
| `link.type` | `home`, `products`, `categories`, `brands`, `tags`, `blog`, `category`, `brand`, `tag`, `product`, `blogCategory`, `post`, `page`, `promotion`, `url`, `external` | Required | Destination kind. Legacy page links become post links. |
| `link.slug` | string | Conditional | Target slug for a record link. |
| `link.promotionId` | string | Conditional | Promotion route identifier. |
| `link.path` | string | Conditional | Internal site path. |
| `link.url` | string | Conditional | Absolute HTTP or HTTPS destination. |
| `children` | array of node | Required | Nested menu nodes. Use [] on leaves. |

## Source check

`src/app/[locale]/admin/system/components/MenusImportSection.tsx` · `src/lib/navigation/headerMenu.ts` · `src/lib/navigation/menuPack.ts`
