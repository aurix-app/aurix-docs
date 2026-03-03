---
description: Choose which product fields are kept in sync and which are managed independently.
---

# Field Rules

Field rules let you decide which parts of your product data are kept in sync from your source system, and which ones each platform manages on its own. This gives you fine-grained control over your product catalog — so you can keep prices perfectly in sync while customizing product names for each channel.

You'll find these settings in the **Field Sync Rules** tab when you open your sync's settings.

![Field rules settings showing synced and independent fields](../.gitbook/assets/sync-settings-field-rules.png)

*Field rules settings showing synced and independent fields.*

## How field rules work

Each field has a simple toggle switch:

- **Synced (on)** — The field is overwritten from your source system every time a sync runs. Your source is the "single source of truth" for this field.
- **Independent (off)** — Each platform keeps its own value for this field. Changes in your source won't affect the destination.

{% hint style="info" %}
**A simple way to think about it**

"Synced" means your POS controls this field, and "independent" means each platform manages it separately.
{% endhint %}

## Available fields

Aurix lets you control eight product fields. Each one has a sensible default, but you can change any of them to fit how your business works.

### Synced by default

These fields stay in sync unless you turn them off. For most stores, keeping these synced is the right call.

**Price** — Your selling price. Keeping this synced means a price change in your POS automatically updates your online store. No more manually updating prices in two places.

**Compare-at Price** — The "was" price used for showing discounts. When synced, sale pricing stays consistent across channels.

**Cost Price** — Your internal cost per unit. Keeping this synced means your margin calculations stay accurate everywhere.

**Stock Quantity** — How many units you have available. This is usually the most important field to keep synced — it prevents you from overselling by making sure your online store reflects your real inventory levels.

### Independent by default

These fields are managed separately on each platform unless you turn sync on. They're independent by default because most stores want different values on different channels.

**Product Name** — The product title. Independent by default because many stores customize product names for their online store — for example, adding keywords or making titles more descriptive for shoppers browsing online.

**Description** — The product description. Independent by default because online store descriptions are often much more detailed than the short labels used in a POS system.

**Images** — Product photos. Independent by default because most stores manage images differently across platforms. Turn this on if your product photos are managed in your POS and you want them to carry over.

**Category** — Product categories and collections. Independent by default because category structures often differ between platforms — your POS might organize products one way, while your online store uses a completely different set of categories.

## When to change the defaults

The defaults work well for most stores. Here are some common reasons you might want to change them:

- **Turn on** name or description sync if you want your POS to be the single source of truth for all product info — no separate management needed.
- **Turn off** price sync if you charge different prices in-store versus online.
- **Turn on** image sync if your product photos are managed in your POS and you want them to automatically appear on your online store.
- **Turn off** stock sync if you keep separate inventory counts for each channel (for example, dedicated online-only stock).

{% hint style="warning" %}
**Synced fields are overwritten**

When a field is set to "synced," the source value overwrites whatever is in the destination on every sync. If you've customized a field in your online store — like a product name or description — turning on sync for that field will replace your customizations with whatever's in your POS.
{% endhint %}

## Resetting to defaults

If you've made changes and want to go back to the original settings, click the **Reset to defaults** button at the top of the field rules tab. This button only appears when your current settings differ from the defaults.

Resetting will set price, compare-at price, cost price, and stock quantity back to synced, and set product name, description, images, and category back to independent.

## What's next?

* [**Product filters**](product-filters.md) - Control which products are included in your sync.
* [**Removed products**](removed-products.md) - What happens when products are deleted.
