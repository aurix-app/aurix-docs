---
description: Control what happens when products are deleted from your POS.
---

# Removed Products

When you delete a product from your POS system, Aurix needs to know what to do with it on your online store. The **Removed Products** setting controls this behavior.

You'll find this setting in the **Removed Products** tab when you open your sync's settings.

![Removed products settings with four policy options](../.gitbook/assets/sync-settings-removed-products.png)

*Removed products settings with four policy options.*

## Your options

**Remove from store** (recommended) — The product is also removed from your online store. This keeps your store and POS in perfect sync. When a product is gone from your POS, it's gone from your store too.

**Hide from store** — The product is hidden from your online store (set to draft or archived), but the data is kept. This is useful if you might bring the product back later — you won't need to re-create it from scratch.

**Keep in store** — The product stays on your online store as-is, even though it's been deleted from your POS. Choose this if your online store carries products that don't always need to match your POS catalog.

**Just notify me** — Nothing changes on your store. The deleted product is noted in the sync report so you can review it and decide what to do manually.

{% hint style="info" %}
**Stick with the default if you're unsure**

"Remove from store" is the default and works best for most businesses because it keeps your catalog consistent. If a product is gone from your POS, it probably shouldn't be on your online store either.
{% endhint %}

## What's next?

* [**Existing data**](existing-data.md) - Handle products that were already in your store.
* [**Error handling**](error-handling.md) - Control what happens when things go wrong.
