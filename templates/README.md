# English pack templates

Copy the folders you need to a working directory. Keep the folder names and `official-pack.json` files intact. Enable English and choose each folder at its matching Admin step. Open the [field reference](../docs/reference/README.md) for editable files, allowed values and defaults.

## Choose a starting point

- **Store identity** — [site-settings](site-settings/) and [seo-pages](seo-pages/) can replace existing configuration. Blank identity fields can apply app defaults. Review all settings afterward.
- **Catalog** — load [brandCategories](brandCategories/), [categories](categories/), [tags](tags/), [brandsData](brandsData/) and [productData](productData/) in order. Keep the English group name aligned with the brand. Keep brand, category and tag slugs aligned with the product.
- **Navigation** — [menus](menus/) supplies a complete two-link English menu. Importing it replaces that language's navigation.
- **Shipping and discounts** — [shipping-templates](shipping-templates/) references SKU `SAMPLE-MOUSE`. [promotions](promotions/) references product slug `desk-mouse`. Update both if you rename the product. The shipping template and promotion start inactive. Import may still assign the template to the SKU.
- **Journal** — import [blogCategories](blogCategories/) before [blogPosts](blogPosts/). The draft article uses category `sample-guides`.
- **Banners** — [carousel](carousel/) contains an image slide. [layout](layout/) supplies a solid page header. Both start inactive.

The mouse and article are drafts. Categories, the brand and the tag are active. Do not load every template into an established store to test one field.

If you add product or article HTML, follow the [HTML rules](../docs/reference/html.md). Inline styles, custom `id` attributes and unapproved classes fail import.
