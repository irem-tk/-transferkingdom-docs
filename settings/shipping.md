# Shipping

Transfer Kingdom POD configures shipping automatically on install, and you stay in full control of what your customers pay.

## Default setup

On install, the app creates:

* A **US Zone** — production and shipping currently originate from a US-based facility to US addresses. (Transfer Kingdom POD is available to US merchants.)
* A delivery profile named **Transfer Kingdom POD** with a default **Flat Rate** method.

## Rate types

You can edit rates in **Shopify Admin → Settings → Shipping and delivery**, in the Transfer Kingdom POD profile:

* **Flat rate** — a fixed price per order.
* **Weight tiers** — bands based on total package weight.
* **Order-amount tiers** — bands based on order subtotal.

{% hint style="info" %}
To offer **free shipping**, set the rate to $0.00. Your wholesale shipping cost still applies as a merchant expense and is charged from your wallet.
{% endhint %}

## Shipping Label Sender

The name printed as the sender ("from") on shipping labels comes from **Settings → General → Shipping Label Sender**. Leave it empty to use the fulfillment provider's name. See [App Settings](app-settings.md#general).

## Delivery time

Delivery time = **production time** (typically 1–2 business days) + **carrier transit time**. Tracking numbers are pushed to Shopify automatically when a shipment leaves our facility.

## When you change fulfillment

If you switch a product to **Self-fulfill**, it's removed from the Transfer Kingdom POD shipping profile and location automatically. See [Fulfillment Settings](fulfillment.md).
