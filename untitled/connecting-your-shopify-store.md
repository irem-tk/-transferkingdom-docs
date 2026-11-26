---
description: >-
  How TK POD connects to Shopify, what it syncs, and how to manage the
  connection.
---

# Connecting Your Shopify Store

TK POD lives inside your Shopify Admin and syncs products, orders, and fulfillment automatically. This page explains how the connection works and how to manage it.

### How the connection works

When you install the app, TK POD establishes a secure connection to your Shopify store and requests permission to access:

* **Product and variant data**  to publish and sync POD products.
* **Order data**  to receive and fulfill orders.
* **Shipping address**  to print and ship orders.
* **Fulfillment data**  to push tracking back to Shopify.

TK POD does **not** access payment card data, browsing behavior, or any data unrelated to fulfillment. See POD Information for the full data and security details.

\[Screenshot: Shopify permission approval screen during install]

### What syncs automatically

Once connected, the following happens without any manual work:

* **Products** you publish from the TK POD catalog appear in your Shopify catalog.
* **Orders** placed on your store are sent to Transfer Kingdom automatically  no CSV export or copy-paste.
* **Tracking numbers** are pushed back to the Shopify order once the shipment leaves our facility.
* **Cancellations** made in Shopify (before production) sync to TK POD.

### Theme app extension

The customer-facing **Product Designer** is delivered through a Shopify Online Store 2.0 **theme app extension**. This is compatible with all modern Shopify themes and requires **no code changes**.

To enable it, add the **TK Designer** block to your product template from the Theme Editor. Full steps are in Getting Started.

### Reinstalling the app

If you uninstall and later reinstall TK POD:

* **Within 48 hours** your existing connection and data are restored automatically. No duplicates are created.
* **After 48 hours**  Shopify's `shop/redact` process may have anonymized historical data, but a fresh connection is established on reinstall.

{% hint style="warning" %}
Uninstalling the app stops TK POD from processing new data for your store immediately. Orders already in production continue to fulfillment.
{% endhint %}

### Troubleshooting the connection

* **Designer not showing on product pages?** Make sure the **TK Designer** block is added to your product template and that you're on an Online Store 2.0 theme. See Troubleshooting.
* **Orders not syncing?** Confirm the app is still installed and authorized in **Settings → Apps and sales channels**.

### Related

* Getting Started
* Product Designer
* POD Information
