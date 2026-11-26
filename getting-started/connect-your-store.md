# Connect Your Store

Transfer Kingdom POD connects to your Shopify store during installation. This page explains what the connection does and what's automatically configured.

## The connection

When you install the app, Shopify asks you to approve the permissions it needs to fulfill your orders — access to products, orders, fulfillment, inventory, locations, themes, and cart transforms. The connection is authenticated securely through Shopify OAuth; your store's access token is encrypted at rest.

{% hint style="success" %}
Your store is connected automatically — this is the first step on the **Getting Started** checklist, and it completes during install.
{% endhint %}

## What syncs automatically

* **Products** — products you publish from the app appear in your Shopify catalog.
* **Orders** — paid orders flow into Transfer Kingdom and enter production.
* **Tracking** — tracking numbers are pushed back to the Shopify order page when shipments leave our facility.
* **Cancellations** — pre-production cancellations are reflected in both systems.

## What's set up for you

On install, the app also provisions:

* A **fulfillment service** and **location** for Transfer Kingdom.
* A **shipping profile** named *Transfer Kingdom POD* with a default flat-rate method (see [Shipping](../settings/shipping.md)).

## Reinstalling

If you uninstall and reinstall within **48 hours**, your data is restored automatically. After that window, a fresh connection is established.

## Next

With your store connected, enable the app in your theme so customers can see their designs in the cart. See [Enable the App in Your Theme](enable-in-theme.md).
