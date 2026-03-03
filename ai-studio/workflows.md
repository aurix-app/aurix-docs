---
description: Connect your rules to product syncs and control when enhancements run.
---

# Workflows

Workflows bring your rules to life. A workflow connects one or more enhancement rules to your product syncs, so the AI knows which products to enhance and in what order. Think of workflows as the engine that powers your AI enhancements.

## How workflows work

A workflow has three main ingredients:

**Steps** — The rules you want to run, in order. Each step is a rule you've already created — like "Professional Description" or "SEO Title." Steps run one after another, and each step can use the output of previous steps as context.

**Linked syncs** — Which product syncs the workflow applies to. This defines the pool of products that will be enhanced.

**Trigger** — When the workflow runs — either automatically after a sync completes, or manually when you decide.

When a workflow runs, it goes through every product in your linked syncs and applies each step in order.

## Workflow statuses

Every workflow has a status that controls whether it's active:

**Draft** — Just created, not running yet. You can edit everything freely.

**Active** — Live and operational. If the trigger is "On Sync," the workflow runs automatically. To make changes, you'll need to pause it first.

**Paused** — Temporarily stopped. No enhancements will run, but you can edit settings and reactivate when ready.

**Archived** — Permanently disabled. The workflow and its history are preserved, but it can't be reactivated.

## Your workflows list

![The Workflows page showing your configured workflows](../.gitbook/assets/workflows-list.png)

*The Workflows page showing your configured workflows.*

The **Workflows** page shows all your workflows with their current status, steps, linked syncs, trigger mode, last run date, and enhancement count.

From here you can create new workflows, edit existing ones, or change their status.

{% hint style="info" %}
You'll need at least one rule before creating a workflow. Head to [Rules](rules.md) to set one up.
{% endhint %}

## What's next?

* [**Create a workflow**](creating-a-workflow.md) - Set up your first enhancement workflow.
* [**Review enhancements**](review.md) - Approve AI-generated changes.
