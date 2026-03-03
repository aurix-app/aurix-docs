---
description: Handle products that were in your store before connecting to Aurix.
---

# Existing Data

When you first connect your online store, it might already have products that don't exist in your POS. These are called "untracked" products — Aurix doesn't have a matching record for them in your source system. The **Existing Data** setting tells Aurix what to do with these products.

You'll find this setting in the **Existing Data** tab when you open your sync's settings.

![Existing data settings for handling untracked products](../.gitbook/assets/sync-settings-existing-data.png)

*Existing data settings for handling untracked products.*

## Your options

**Remove untracked products** (recommended) — Products in your store that don't exist in your POS will be removed. This ensures your online catalog exactly matches your POS inventory. After the sync, every product on your store will be one that's tracked and managed by Aurix.

**Keep untracked products** — Products in your store that don't exist in your POS will be left alone. They'll stay on your store but won't be managed by Aurix — they won't be updated, and their stock levels won't be tracked.

{% hint style="warning" %}
**Watch out for inconsistencies**

If you choose "Keep untracked products," your online store may show products that aren't actually available in your POS. This can lead to customers ordering items you don't have in stock.
{% endhint %}

{% hint style="info" %}
**This mostly matters for your first sync**

This setting mainly matters when you first connect your store and run your initial sync. After that, all new products come through the sync process and are tracked automatically.
{% endhint %}

## What's next?

* [**Removed products**](removed-products.md) - Control what happens when POS products are deleted.
* [**Error handling**](error-handling.md) - Control what happens when things go wrong.
