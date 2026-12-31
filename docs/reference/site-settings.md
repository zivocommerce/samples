# site-settings

Admin step 1 · [Editable JSON](../../templates/site-settings/data.json) · [Schema](../../schemas/site-settings.schema.json) · [Demo](../../examples/zivo/site-settings/)

Place `data.json` under `site-settings/`. Include the root [manifest](../../templates/site-settings/official-pack.json). See [field conventions](README.md#reading-the-tables).

Importing settings writes site defaults and asset paths even when only email is supplied. Leave name and URL empty in shared samples. A blank name becomes the app default, currently `ZivoCommerce`, until you set the store name in Admin. The importer declares smtpHost, smtpPort, smtpUsername, smtpPassword, imapHost and imapPort but does not write them. The schema excludes them. Never put credentials in a pack.

## Fields

| Field | Type or choices | Presence | Meaning |
| --- | --- | --- | --- |
| `site` | object | Optional | Store identity and copy. |
| `site.name` | string | Optional | Fallback store name. Blank uses app defaults. |
| `site.url` | string | Optional | Public store URL. Blank uses app defaults. Trailing slashes are removed. |
| `site.names` | map of string | Optional | Localized store names. Missing maps become empty. |
| `site.tagline` | string | Optional | Only a nonblank tagline is written. |
| `site.cacheVersion` | string | Optional | Optional nonblank cache version string. |
| `site.emailFromName` | string | Ignored | Legacy sender label. Not saved by this importer. Official samples omit it. |
| `site.emailFromAddress` | string | Ignored | Legacy sender address. Not saved by this importer. Official samples omit it. |
| `assets` | object | Optional | Brand images. |
| `assets.logo` | string | Optional | Main logo filename under img/. Missing values use theme assets. |
| `assets.logoWhite` | string | Optional | Light logo filename under img/. Missing values use theme assets. |
| `assets.favicon` | string | Optional | Site icon filename under img/. Missing values use theme assets. |
| `email` | object | Optional | Mailbox switch. Omit this object to leave it unchanged. |
| `email.imapEnabled` | boolean | Default `false` | Only true enables polling. Supplying an empty email object disables it. |

## Source check

`src/app/[locale]/admin/system/components/SiteSettingsImportSection.tsx`
