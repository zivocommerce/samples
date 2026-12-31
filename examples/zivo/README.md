# Zivo Devices

A sample electronics store with 31 published products with 62 SKUs, six fictional brands, six product categories, seven tags and 14 published posts across two blog categories. Each post includes English, Chinese, Japanese and Korean editions. Prices use USD.

[Follow the 14-step import order](../../docs/import-guide.md). Select individual pack folders under this directory.

## What to inspect

- [Arc Watch](productData/01_vecaro-arc-watch/data.json) has two band colors.
- [Folio Laptop](productData/12_xyron-folio-laptop/data.json) has eight combinations of finish, memory and storage. Compare the sold-out silver 32 GB / 512 GB model with the graphite 32 GB / 1 TB model with three left.
- [Pebble Buds](productData/05_vecaro-pebble-buds/data.json) maps two finishes to distinct SKUs and images.
- [Desk journal](blogPosts/desk-for-a-small-room/) shows the two-photo layout used for all five journal stories in four languages.
- [Layout](layout/data.json) defines feature blocks and the page and footer bands. [Carousel](carousel/) provides the homepage slides.
- [Promotions](promotions/data.json) includes an active USD 30 discount on orders of USD 300 or more. The desk accessory campaign takes 10% off two keyboards and a mouse. The 15% game night campaign starts disabled. Check dates and eligibility after import.

## Store identity

Zivo Devices is the fictional retailer. Search titles and descriptions identify the ZivoCommerce demo, and the footer call to action and official posts explain that orders are for demonstration only. For a live store, replace both the page overrides and the SEO fields in products, brands, categories, tags and posts. Changing the store name alone leaves these fields in place.

## Before sharing your store

The settings pack includes demonstration logos and a favicon. It sets the name to **Zivo Devices** in all four languages, the tagline to **ZivoCommerce Demo Store** and the public URL to `https://demo.zivocommerce.com`. Edit [site.url](site-settings/data.json) before importing on another domain. Configure your own sender, links and domain. Replace sample pickup details and policy pages. Keep checkout in test mode while exploring.

Product and article HTML follows the [HTML rules](../../docs/reference/html.md).
