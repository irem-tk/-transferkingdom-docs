# Orders & Fulfillment

How an order moves from your storefront to your customer's door.

## The order lifecycle

1. A customer checks out on your Shopify store.
2. Once the order is marked **paid**, it syncs to Transfer Kingdom and enters production (for products we fulfill).
3. We **print** and run **quality control**.
4. We **pack** the order.
5. We **ship** it and push the **tracking number** back to the Shopify order page.

{% hint style="info" %}
**When** an order enters production depends on the product's fulfillment **method** (Auto vs. Manual), and **who** produces it depends on its **provider** (Transfer Kingdom vs. Self-fulfill). Configure both in [Fulfillment Settings](../settings/fulfillment.md).
{% endhint %}

## Production time

Most orders enter and clear production within **1–2 business days** after payment. Total delivery time adds carrier transit on top of that.

## Order statuses

Orders progress through stages such as New → Design attached → Exported → In production → Ready to ship → Shipped → Delivered. Some orders may sit in On hold (for example, awaiting a wallet balance or a fulfillment request).

## Tracking

The tracking number is pushed to the Shopify order page automatically as soon as the shipment leaves our facility.

## Cancellations

Orders can be cancelled **before production** only. Once an item is in production it can't be cancelled.

## Manually created orders

Draft orders you create in Shopify behave like storefront orders — once they're marked paid they sync to Transfer Kingdom and enter production (subject to the product's fulfillment method).

## Self-fulfilled orders

For products set to **Self-fulfill**, you print and ship yourself — these orders are not charged and are not sent to Transfer Kingdom's queue. See [Fulfillment Settings](../settings/fulfillment.md).

## Troubleshooting

Order stuck beyond 3 days, missing tracking, or not syncing? See [Troubleshooting](../reference/troubleshooting.md).
