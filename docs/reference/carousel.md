# carousel

Admin step 12 · [Editable JSON](../../templates/carousel/data.json) · [Schema](../../schemas/carousel.schema.json) · [Demo](../../examples/zivo/carousel/)

Place `data.json` under `carousel/`. Include the root [manifest](../../templates/carousel/official-pack.json). See [field conventions](README.md#reading-the-tables).

Existing rows match by slug and locale and may be replaced. Use HOME with an image.

## Fields

| Field | Type or choices | Presence | Meaning |
| --- | --- | --- | --- |
| `[].slug` | string | Required | Stable key. Keep it unique within this collection. |
| `[].locale` | string | Required | Enabled content language. Use one row per language. |
| `[].position` | `HOME` | Optional | Homepage slide. Defaults to HOME. |
| `[].image` | string | Required | Filename in the pack’s img/ folder. |
| `[].url` | string | Optional | Destination URL or internal path. |
| `[].sortOrder` | integer | Default `0` | Display order. |
| `[].isActive` | boolean | Default `true` | Enable the record on creation. |
| `[].startDate` | string | Optional | Start of visibility. |
| `[].endDate` | string | Optional | End of visibility. |
| `[].eyebrow` | map of string | Optional | Small heading. |
| `[].title` | map of string | Optional | Main heading. |
| `[].subtitle` | map of string | Optional | Supporting copy. |
| `[].buttonText` | map of string | Optional | Action label. |

## Source check

`src/app/[locale]/admin/system/components/BannerImportSection.tsx` · `src/lib/banners/bannerImport.ts` · `src/lib/banners/positions.ts` · `src/lib/banners/bannerSurface.ts`
