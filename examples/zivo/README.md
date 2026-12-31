# Zivo Devices

A sample electronics store with 31 published products, six fictional brands, six product categories, seven tags and 14 published posts across two blog categories. Each post includes English, Chinese, Japanese and Korean editions. Prices use USD.

[Follow the 14-step import order](../../docs/import-guide.md). Select individual pack folders under this directory.

## What to inspect

- [Arc Watch](productData/01_vecaro-arc-watch/data.json) shows a single SKU with a sale price, dimensions and specifications.
- [Pebble Buds](productData/05_vecaro-pebble-buds/data.json) maps two finishes to distinct SKUs and images.
- [Desk journal](blogPosts/desk-for-a-small-room/) keeps four translations beside one shared image directory.
- [Layout](layout/data.json) defines feature blocks and the page and footer bands. [Carousel](carousel/) provides the homepage slides.
- [Promotions](promotions/data.json) includes an active USD 30 discount on orders of USD 300 or more. Check dates and eligibility after import.

## Before sharing your store

The settings pack includes demonstration logos and a favicon. Store names, domain and tagline are blank so the pack carries no live site identity. After import, a blank name becomes the app default until you set it in Admin. Configure your own sender, links and domain. Replace sample pickup details and policy pages. Keep checkout in test mode while exploring.

Product and article HTML follows the [HTML rules](../../docs/reference/html.md).
