---
description: Control which products are included in your sync.
---

# Product Filters

Product filters let you control exactly which products are included in a sync. By default, every product from your source syncs over — but if you want to narrow things down, you can filter by images, SKU patterns, or price range.

You'll find these settings in the **Product Filters** tab when you open your sync's settings.

![Product filters settings for controlling which products sync](../.gitbook/assets/sync-settings-product-filters.png)

*Product filters settings for controlling which products sync.*

{% hint style="info" %}
**Filters work together**

All filters are combined — a product must match every active filter to be included. If you don't set any filters, every product from your source will sync.
{% endhint %}

## Images filter

Turn on **Only sync products with images** to skip any products that don't have photos attached. This is useful if you only want to show products with pictures on your online store — no one wants to browse a catalog full of blank image placeholders.

When this is off (the default), all products sync regardless of whether they have images.

## SKU filters

You can include or exclude products based on their SKU — the product code your POS uses to identify each item.

### Include patterns

In the **Only include these SKUs** field, enter comma-separated patterns to limit which products sync. You can use two special characters:

- **\*** matches any number of characters
- **?** matches exactly one character

For example:

- `PROD-*` matches any SKU starting with "PROD-" (like PROD-100, PROD-SHOES, etc.)
- `SKU-????-01` matches SKUs like "SKU-ABCD-01" or "SKU-1234-01" — anything with exactly four characters in the middle

Leave this field empty to include all products regardless of SKU.

### Exclude patterns

In the **Exclude these SKUs** field, enter patterns for products you want to skip. This uses the same pattern format as the include field.

{% hint style="warning" %}
**Excludes always win**

If a product matches both an include pattern and an exclude pattern, it will be excluded. Exclude patterns always take priority.
{% endhint %}

Leave both fields empty to include all products regardless of SKU.

## Price range

Set a **minimum** and/or **maximum** price to only sync products within a specific price range. For example, you might only want to sync products over $10 to your online store, or exclude high-ticket items from a particular channel.

Leave either field empty for no limit on that end. If you leave both empty, all products sync regardless of price.

## How filters combine

When you set multiple filters, a product must pass **all** of them to be included. For example, if you turn on the images filter and set a minimum price of $10, only products that have images **and** cost at least $10 will sync.

Here's a quick example of how stacking filters works:

- **Images filter** on + **Price minimum** $10 + **Include SKU** `SHOES-*` = only products that have photos, cost $10 or more, and have a SKU starting with "SHOES-" will be included.

If a product fails any single filter, it won't be synced — even if it passes all the others.

## What's next?

* [**Field rules**](field-rules.md) - Choose which product fields stay in sync.
* [**Removed products**](removed-products.md) - What happens when products are deleted.
