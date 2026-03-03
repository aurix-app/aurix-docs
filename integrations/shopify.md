---
description: Connect your Shopify store to sync products with Aurix.
---

# Shopify

Connecting your Shopify store lets Aurix pull in your entire product catalog and keep it in sync. The setup takes about 2 minutes and uses Shopify's secure authorization — you won't need to share any passwords.

{% hint style="info" %}
**Before you start**

You'll need to be logged in to your Shopify store as a store owner or staff member with app permissions.
{% endhint %}

## Connecting your store

**Step 1: Go to Integrations**

From your dashboard, click **Products** in the sidebar, then click **Integrations**.

**Step 2: Click Connect on Shopify**

Find the Shopify card in the **Available Integrations** section and click **Connect**.

**Step 3: Enter your store URL**

A dialog will ask for your Shopify store URL. Type in your store's address — it looks like `your-store.myshopify.com`. Then click **Connect**.

**Step 4: Authorize in Shopify**

You'll be redirected to Shopify's website. Log in if needed, then click the button to authorize Aurix. This gives Aurix permission to read and update your products and inventory.

**Step 5: Set up webhooks**

After authorizing, you'll see a webhook setup screen. We recommend choosing **Automatic** — Aurix will handle everything for you. Just click **Set Up Automatically** and you're done.

## Webhook setup options

Webhooks let Shopify notify Aurix when products change in your store. There are two ways to set them up:

{% tabs %}
{% tab title="Automatic (Recommended)" %}
Aurix creates and manages webhooks for you. Just click **Set Up Automatically** and you're all set. This is the easiest option and works for most stores.
  {% endtab %}
  {% tab title="Manual" %}
If you prefer to set up webhooks yourself (or your Shopify permissions require it), Aurix will give you a **Webhook URL** and a **Signing Secret**. Copy both, then go to your Shopify admin under **Settings** then **Notifications** then **Webhooks**. Add a new webhook pointing to the URL Aurix provided, and use the signing secret for verification.
  {% endtab %}
{% endtabs %}

{% hint style="warning" %}
**Don't lose your credentials**

If you choose manual setup, make sure to copy both the webhook URL and signing secret before closing the dialog. You'll need both to complete the setup in Shopify.
{% endhint %}

## After connecting

Once connected, your Shopify store will appear in the **Connected Integrations** table with a **Connected** status badge.

You can now create a product sync to start pulling products from Shopify into Aurix. Head to [Product Sync](../sync/README.md) to set that up.

{% hint style="info" %}
**Need to change your webhook setup?**

Shopify connections include a **Settings** option in the Connected Integrations table where you can reconfigure your webhook setup at any time.
{% endhint %}

## What's next?

* [**Set up product sync**](../sync/README.md) - Start syncing products from your Shopify store.
* [**Connect another platform**](README.md) - Link more sales channels to Aurix.
