---
description: Platform-specific sync options for your connected stores.
---

# Platform Settings

Some platforms have extra settings that control how syncing works specifically for that platform. These settings appear in the **Platform Settings** tab when you're syncing to a platform that supports them.

{% hint style="info" %}
**Shopify only (for now)**

Currently, platform-specific settings are available for Shopify. If you're syncing to another platform, you can skip this page.
{% endhint %}

## Shopify settings

![Shopify platform settings for out-of-stock behavior and real-time sync](../.gitbook/assets/sync-settings-platform-settings.png)

*Shopify platform settings for out-of-stock behavior and real-time sync.*

### Out of stock behavior

This controls what happens to products on your Shopify store when they run out of stock.

**Keep visible** (default) — Products stay visible on your Shopify store even when they're out of stock. Customers can browse them but can't add them to cart.

**Hide product** — Products are automatically set to "Draft" (hidden) when they run out of stock. When you restock them, they'll automatically become visible again.

Choose "Hide product" if you don't want out-of-stock items showing up in your online store.

### Real-time inventory sync

This controls whether inventory changes from Shopify are synced immediately or only during scheduled sync runs.

**Enabled** (recommended) — When someone buys something on Shopify, the inventory count is immediately updated in your POS and any other connected stores. This helps prevent overselling.

**Disabled** — Inventory only updates during scheduled sync runs. Changes from Shopify sales won't be reflected until the next sync.

{% hint style="warning" %}
**Overselling risk**

We strongly recommend keeping real-time inventory sync enabled. Without it, if a product sells on Shopify, your other platforms won't know about it until the next sync — which could lead to overselling.
{% endhint %}

## What's next?

* [**Monitoring**](monitoring.md) - Track sync history and review changes.
* [**Back to sync overview**](README.md) - See all sync settings.
