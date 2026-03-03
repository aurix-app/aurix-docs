---
description: Set up an enhancement workflow to connect your rules to product syncs.
---

# Creating a Workflow

Creating a workflow takes just a few minutes. You'll name it, add your rules as steps, link it to one or more syncs, and choose how it should be triggered. Once active, the workflow handles the rest.

![The Create Workflow form with steps, syncs, and trigger settings](../.gitbook/assets/create-workflow.png)

*The Create Workflow form with steps, syncs, and trigger settings.*

## Setting up your workflow

**Step 1: Name your workflow**

Give your workflow a clear name, like "Product Content Enhancement" or "Shopify Listing Optimizer." This helps you identify it in your workflows list.

**Step 2: Add steps**

Steps are the rules your workflow will run. Click **Add step** and select a rule from the dropdown. Each rule appears with its type (Description, Title, or Category) so you know what it does.

Steps run in order from top to bottom. Each step's output feeds into the next step as context — for example, if your first step writes a description and your second step optimizes the title, the AI can use the new description to write a better title.

Use the arrow buttons to reorder steps, or the X button to remove one.

{% hint style="info" %}
Each workflow can only have one step per enhancement type. For example, you can't add two different description rules to the same workflow.
{% endhint %}

**Step 3: Link your syncs**

Select which product syncs this workflow should apply to. Check the box next to each sync you want to include. The number in parentheses shows how many products are in that sync.

You can link multiple syncs — the workflow will enhance products from all of them.

{% hint style="warning" %}
You need at least one active product sync before you can create a workflow. If you don't see any syncs listed, head to [Product Sync](../sync/README.md) to create one.
{% endhint %}

**Step 4: Choose a trigger mode**

This controls when the workflow runs:

    **On Sync** (default) — The workflow runs automatically every time one of your linked syncs completes. This is the easiest option — your products stay enhanced without any manual work.

    **Manual** — The workflow only runs when you trigger it yourself. Choose this if you want full control over when enhancements are generated.

**Step 5: Set the push destination**

This controls where approved enhancements are sent:

    **Target only** (default) — Enhancements are pushed to the destination platform (like Shopify). Your source system stays unchanged.

    **Source only** — Enhancements are pushed back to your source system (like your POS). The destination platform stays unchanged.

    **Both** — Enhancements are pushed to both your source and destination systems.

{% hint style="info" %}
If you're not sure, "Target only" is a safe choice. You can always change this later.
{% endhint %}

**Step 6: Choose approval settings**

By default, enhancements require your approval before they're pushed. This means you'll review each AI-generated change before it goes live.

If you turn off **Require Approval**, enhancements are auto-approved and pushed immediately after generation — no review step.

{% hint style="warning" %}
We recommend keeping approval enabled, at least while you're getting started. This gives you a chance to review the AI's work before it reaches your store.
{% endhint %}

## After creating your workflow

Once created, your workflow starts in **Draft** status. To start running enhancements:

1. Review your settings one more time.
2. Click **Activate** in the actions menu on the workflows list.

If the trigger is set to "On Sync," the workflow will run automatically the next time a linked sync completes. If it's set to "Manual," click the play button on the workflow to trigger a run.

{% hint style="info" %}
When you activate a workflow, Aurix checks for conflicts with other active workflows. If another workflow already enhances the same field for the same products, you'll see a message asking you to resolve the overlap first.
{% endhint %}

## Editing a workflow

You can edit a workflow at any time by clicking its name or the edit icon in the workflows list.

If the workflow is active, you'll need to pause it first before you can change the steps or linked syncs. The name, trigger mode, push destination, and approval settings can always be changed.

To pause a workflow, click **Pause** in the actions menu. Make your changes, then activate it again when you're ready.

## What's next?

* [**Review enhancements**](review.md) - Approve AI-generated changes before they go live.
* [**Monitor activity**](activity.md) - Track workflow runs and performance.
