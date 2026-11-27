# Fulfillment

Open the app and go to **Fulfillment**. This is where you decide **who fulfills** each product and **when** production starts.

## Two core settings

* **Who fulfills (Provider):**
  * **Fulfilled by Transfer Kingdom** — we produce and ship. The order is charged from your wallet for the wholesale production plus shipping cost.
  * **Self-fulfill** — you print and ship the product yourself. You're **never charged**, and these products are removed from the Transfer Kingdom shipping profile and location.
* **When production starts (Method):**
  * **Auto** — queues the order for production immediately.
  * **Manual** — waits until you click **Request fulfillment** on the order in your Shopify admin.

{% hint style="warning" %}
Changes only affect **new** orders, not existing ones.
{% endhint %}

## Defaults

Two groups, each with its own rules:

* **Custom products** — choose the default **provider** and **method**. You can leave fulfillment to us or do it yourself.
* **My products** — the provider is **locked to Transfer Kingdom** 🔒. We're the only ones who produce these; you only choose the method.

Each group shows how many products use that default.

<figure><img src="../.gitbook/assets/fulfillment-01-defaults.png" alt="The Defaults section: Custom products vs My products"><figcaption>The Defaults section: Custom products vs My products</figcaption></figure>

## Per-product overrides

In the **Products** section below, you can filter by **All**, **Custom products**, and **My products**, search by title, or list by provider. For any product, you can override the default:

* **Fulfillment provider** menu: **Default** (uses the group default), **Transfer Kingdom** (we produce it), or **Self-fulfill** (you fulfill it).
  * Self-fulfill is only available for **Custom products**; **My products** are always produced by Transfer Kingdom.
* **Method** menu: **Default**, **Auto**, or **Manual**.

<figure><img src="../.gitbook/assets/fulfillment-02-provider-dropdown.png" alt="A product's Fulfillment provider dropdown"><figcaption>A product's Fulfillment provider dropdown</figcaption></figure>

## How this ties to cost

```
Fulfilled by Transfer Kingdom → charged from your wallet (wholesale + shipping)
Self-fulfilled                → never charged (you print and ship)
```

When you change a provider, the app automatically syncs the Shopify delivery profile and location (self-fulfilled products are removed from the TK profile).
