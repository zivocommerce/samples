# Product and article HTML

Admin import checks product `detailContent` and article `content` against the store editor policy in `src/lib/richText/policy.ts`. The same rules apply when you save in Admin. JSON Schema does not test this policy.

These checks exist to prevent cross-site scripting (XSS) and to keep requests compatible with the AWS Amplify Gen 3 firewall. Unsupported markup causes the product or language edition to fail import. Fix the source file and retry.

See the [store editor policy](https://github.com/zivocommerce/zivocommerce/blob/develop/docs/guide/running-the-admin.md) for the application wording.

## Allowed markup

Use headings, paragraphs, lists, figures, links, tables and images. Product and article images must be PNG, JPEG or WebP. Local filenames in `img/` or `detail/` are resolved on import.

Allowed classes are only these theme tokens:

| Class | Suggested use |
| --- | --- |
| `zivo-note`, `zivo-warning` | A paragraph or section with a note or warning |
| `zivo-highlight` | A highlighted span |
| `zivo-columns`, `zivo-gallery` | A container with responsive columns or images |
| `zivo-button` | A link styled as a button |
| `zivo-table` | A table with a tinted header and alternating row bands |
| `zivo-text-center` | A centered heading or paragraph |
| `zivo-youtube` | A wrapper holding one YouTube link that is shown as a video player |

Any other class is rejected, including utility classes copied from another site.

## Rejected markup

The importer rejects, among other things:

- Inline styles such as `style="text-align:center"` or `style="color:red"`
- Custom `id` attributes
- Event handlers such as `onclick`
- `<script>`, `<style>`, inline SVG, and SVG image files
- Embedded frames other than YouTube
- Unapproved classes

`id` on a menu item is unrelated. That field belongs to the menus pack, not to product or article HTML.

YouTube embeds may arrive as an `<iframe>` or as this stored form. The Gen 3 firewall blocks request bodies that contain `<iframe>`, so packs should use the stored form:

```html
<div class="zivo-youtube"><a href="https://www.youtube.com/watch?v=VIDEO_ID">YouTube</a></div>
```

Replace `VIDEO_ID` with the 11-character video ID. Add `&amp;t=90` to start at 90 seconds.

The demo catalog already follows these rules. Keep new HTML inside the same set when you edit a pack.
