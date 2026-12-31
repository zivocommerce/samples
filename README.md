# ZivoCommerce samples

Import a working catalog into [ZivoCommerce](https://github.com/zivocommerce/zivocommerce), build your own store data, or validate exports before opening Admin.

| Start here | What you get |
| --- | --- |
| [Zivo Devices](examples/zivo/README.md) | A complete demo with 31 products, 14 articles, four languages and 14 import packs |
| [English templates](templates/README.md) | A small, connected example for every Admin import step |
| [Field reference](docs/reference/README.md) | Required fields, defaults, conditional rules and repeat import behavior |
| [JSON Schemas](schemas/) | Standalone Draft 7 schemas for each data format and the shared manifest |
| [HTML rules](docs/reference/html.md) | Allowed classes, and the inline-style, `id` and XSS limits on import |

Keep this repository beside the app or clone it into the app's `samples/` directory. The full demo packs live under [examples/zivo](examples/zivo/). Starter packs live under [templates](templates/). Select the folder that contains `official-pack.json`.

## Try one product

Download and extract this repository. In a development store with English enabled, open **Admin → System → Import Official Data**. Use the matching step for each folder under [templates](templates/).

1. Import [brandCategories](templates/brandCategories/), [categories](templates/categories/) and [tags](templates/tags/).
2. Load [brandsData](templates/brandsData/) and then [productData](templates/productData/).
3. Open the draft **Wireless desk mouse**. Check its image, Sample Studio brand, Office tag and USD 18 price.

Select the folder containing `official-pack.json` each time. The app expects theme `zivo`. Follow the [full import guide](docs/import-guide.md) to try checkout data, navigation and content.

Product details and journal articles must follow the [HTML rules](docs/reference/html.md). Inline styles, custom `id` attributes and unapproved classes fail import.

**Use a disposable store for the demo.** Its products and posts are published and its promotion is active. Imports can replace site settings, SEO, navigation and banners. Catalog rows stay unless **Update existing records** is on. The demo sets the public URL to `https://demo.zivocommerce.com`. If you host it elsewhere, edit `site.url` before importing site settings. Review sample images, contacts, policies, prices and shipping arrangements before any public use.

This repository is licensed under the [Apache License 2.0](LICENSE).
