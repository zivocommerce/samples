# Import Zivo Devices

Use a fresh local or preview store. Confirm the import theme is `zivo`. Enable the content languages you want to load before starting. The full set is `en`, `zh`, `ja` and `ko`. Public URLs for those languages are `/`, `/cn`, `/jp` and `/kr`.

Keep this repository beside the app, or clone it into the app's `samples/` directory. Demo packs are under `examples/zivo/`.

In **Admin → System → Import Official Data**, select one folder per step. Wait for each summary and resolve failures before importing dependent records. The links below show the contents of each folder. Select the corresponding directory on disk.

**Before step 1**, change `site.url` in [data.json](../examples/zivo/site-settings/data.json) if your store runs anywhere other than `https://demo.zivocommerce.com`. Skip step 1 to keep your current branding and URL.

| Step | Directory | Check after import |
| --- | --- | --- |
| 1 | [site-settings](../examples/zivo/site-settings/) | Zivo Devices name, tagline, public URL, logos and favicon |
| 2 | [seo-pages](../examples/zivo/seo-pages/) | Localized titles and descriptions |
| 3 | [brandCategories](../examples/zivo/brandCategories/) | English names used by brand records |
| 4 | [categories](../examples/zivo/categories/) | Product categories and thumbnails |
| 5 | [tags](../examples/zivo/tags/) | Tag slugs |
| 6 | [brandsData](../examples/zivo/brandsData/) | Brand logos and category membership |
| 7 | [menus](../examples/zivo/menus/) | Navigation labels for enabled languages |
| 8 | [productData](../examples/zivo/productData/) | Prices, variants, gallery and stock |
| 9 | [shipping-templates](../examples/zivo/shipping-templates/) | Shipping zones and demo pickup points |
| 10 | [blogCategories](../examples/zivo/blogCategories/) | Official and Notes categories |
| 11 | [blogPosts](../examples/zivo/blogPosts/) | Localized posts, covers and links |
| 12 | [carousel](../examples/zivo/carousel/) | Slide images and destinations |
| 13 | [layout](../examples/zivo/layout/) | Feature blocks and page bands |
| 14 | [promotions](../examples/zivo/promotions/) | Active dates, threshold and discount |

For a catalog-only trial, start with steps 3–6 and 8. Skip site-wide settings if you want to keep your branding. After loading, refresh Admin and inspect the storefront in each enabled language. Follow menu links, switch a variant and check the cart.

Product `detailContent` and article `content` must follow the [HTML rules](reference/html.md). Inline styles, custom `id` attributes, scripts, SVG and unapproved classes fail import. JSON Schema does not test this policy.

## Repeating an import

Back up existing data before applying packs to a populated store. By default, a repeat import fills missing translations while preserving existing product and promotion text. Turn on **Update existing records** to rewrite matching catalog rows from the pack. Product stock stays unless **Overwrite existing stock with pack values** is also on. Brand logos, matching banners, settings, SEO and menu content can be replaced. Read the confirmation for the selected step. Use the editor for targeted corrections.

## Validate a copy before importing

Use the [field reference](reference/README.md) to choose a schema. A validator that supports JSON Schema Draft 7 can check documents individually. For example, with an installed Ajv CLI, run the following from the repository root.

```sh
ajv validate -s schemas/official-pack.schema.json -d templates/productData/official-pack.json
ajv validate -s schemas/productData.schema.json -d templates/productData/desk-mouse/data.json
```

Compare each manifest with its folder and the target theme. Check every SKU, language, filename and cross-pack slug against the actual store. Local structural checks cannot confirm that an upload or database write will succeed.

## If a step fails

- **Rejected folder** — select the pack directory containing the manifest, not the parent theme or an individual record.
- **Missing image** — match filename, extension and case. Check the record's image directory. Use JPEG, PNG or WebP for products and posts.
- **Missing content** — check language selection, dependencies, publication state and skipped records. Compare the saved record after reloading with the storefront preview.
- **Failed request** — keep the original file. Reproduce with a draft, new identifiers and a small local image in a test store. Inspect the request and response before assigning a cause.
- **Rejected HTML** — remove inline styles, custom `id` attributes, scripts, SVG and unapproved classes. Use only the [allowed theme classes](reference/html.md). Store YouTube as a `zivo-youtube` link, because the Gen 3 firewall blocks `<iframe>` in the request body.
