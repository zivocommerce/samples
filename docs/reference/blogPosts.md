# blogPosts

Admin step 11 · [Editable JSON](../../templates/blogPosts/desk-guide/data_en.json) · [Schema](../../schemas/blogPosts.schema.json) · [Demo](../../examples/zivo/blogPosts/)

Place `<slug>/data_<language>.json or <slug>/data.json` under `blogPosts/`. Include the root [manifest](../../templates/blogPosts/official-pack.json). See [field conventions](README.md#reading-the-tables).

Use one object per language or an array. Split files take precedence over data.json. Keep the folder name equal to the slug for image resolution. Existing slug and language pairs are skipped unless **Update existing records** is on. Disabled languages are skipped. Title and content are required by this authoring profile even though the form can supply empty strings.

## Post

| Field | Type or choices | Presence | Meaning |
| --- | --- | --- | --- |
| `title` | string | Required | Article title. |
| `slug` | string | Required | Stable key. Keep it unique within this collection. |
| `language` | string | Required | Enabled content language, such as en. |
| `content` | string | Required | Article HTML. Follow the [HTML rules](html.md). |
| `excerpt` | string | Optional | Short summary. |
| `categorySlug` | string | Required | Existing blog category slug. |
| `coverImage` | string | Optional | Image filename in the article’s img/ folder. |
| `tags` | array of string | Default `[]` | Article tag strings. |
| `isPublished` | boolean | Default `true` | Explicitly set false for drafts. |
| `publishedAt` | string | Optional | Defaults to import time for published posts and null for drafts. |
| `seoTitle` | string | Optional | Search title. |
| `seoDescription` | string | Optional | Search summary. |
| `authorId` | string | Ignored | Legacy metadata. Ignored by the import form. Official samples omit it. |
| `viewCount` | integer | Ignored | Legacy counter. Ignored by the import form. Official samples omit it. |

See the [HTML rules](html.md) for supported markup, allowed classes, and the ban on inline styles and custom `id` attributes.

## Source check

`src/app/[locale]/admin/system/components/BlogPostImportSection.tsx` · `src/lib/admin/blogPostImportUpdate.ts` · `src/lib/richText/policy.ts`
