# layout

Admin step 13 · [Editable JSON](../../templates/layout/data.json) · [Schema](../../schemas/layout.schema.json) · [Demo](../../examples/zivo/layout/)

Place `data.json` under `layout/`. Include the root [manifest](../../templates/layout/official-pack.json). See [field conventions](README.md#reading-the-tables).

Existing rows match by slug and locale and may be replaced. BLOCK needs an image. PAGE_HERO and CTA accept an image, a color or both. Use distinct slugs for different placements.

## Fields

| Field | Type or choices | Presence | Meaning |
| --- | --- | --- | --- |
| `[].slug` | string | Required | Stable key. Keep it unique within this collection. |
| `[].locale` | string | Required | Enabled content language. Use one row per language. |
| `[].position` | `BLOCK`, `PAGE_HERO`, `CTA` | Required | Feature block, page header or footer band. |
| `[].image` | string | Conditional | Filename in the pack’s img/ folder. |
| `[].url` | string | Optional | Destination URL or internal path. |
| `[].sortOrder` | integer | Default `0` | Display order. |
| `[].isActive` | boolean | Default `true` | Enable the record on creation. |
| `[].startDate` | string | Optional | Start of visibility. |
| `[].endDate` | string | Optional | End of visibility. |
| `[].eyebrow` | map of string | Optional | Small heading. |
| `[].title` | map of string | Optional | Main heading. |
| `[].subtitle` | map of string | Optional | Supporting copy. |
| `[].buttonText` | map of string | Optional | Action label. |
| `[].backgroundColor` | string | Conditional | Hex color on PAGE_HERO and CTA only. |

## Source check

`src/app/[locale]/admin/system/components/BannerImportSection.tsx` · `src/lib/banners/bannerImport.ts` · `src/lib/banners/positions.ts` · `src/lib/banners/bannerSurface.ts`
