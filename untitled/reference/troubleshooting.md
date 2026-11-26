# Troubleshooting

Quick fixes for the most common issues. Still stuck? Email **support@transferkingdom.com** with your store URL and the Shopify order number — we respond within one business day.

## The designer / customize button doesn't show on the product page

This is the most common setup issue, and it usually isn't the block itself. Check, in order:

1. **Is the product template assigned?** Custom products need a dedicated theme template (e.g. `custom-dtf`). In **Shopify Admin → the product → Theme template**, select the matching template and **Save**. See [Product Designer](../products/product-designer.md).
2. **Is the TK Designer Button block on that template?** Open the template in the theme editor and confirm the block is present under the product information section.
3. **Is the theme Online Store 2.0?** App blocks require a modern theme. Vintage themes need the manual snippet — see [App Settings → Manual integration](../settings/app-settings.md#manual-integration-who-needs-it).
4. **Was the product published from the app?** The button only appears on products published through the Transfer Kingdom POD flow (they carry the metafields the block needs).

## Customers can still "Add to cart" without designing

On the custom product's template, the theme's native **Buy buttons** block should be **hidden**, so customers must design (or choose options) first. Open the template in the theme editor and hide the Buy buttons block.

## The design preview doesn't show in the cart

Enable the **TK Cart Design Links** app embed in your theme (**Settings → Theme Setup**, or the theme editor's App embeds panel). On Vintage themes, add the manual snippet. See [Enable the App in Your Theme](../getting-started/enable-in-theme.md).

## Price looks wrong at checkout

If option-based products show the catalog price instead of the configured price, enable **Checkout pricing** in **Settings → Theme Setup**.

## A product won't publish

Make sure a **retail price** is set and your store connection is active (**Settings → General → Status: Connected**).

## An order is stuck

Most orders clear production within 1–2 business days. If an order is stuck beyond **3 days**, contact support.

## Missing tracking

Tracking is pushed to Shopify as soon as the shipment leaves our facility. If it hasn't shipped yet, tracking won't be present.

## Orders aren't syncing

Confirm the app is installed, the order is marked **paid**, and the store is connected. If it still doesn't sync, contact support.

## Permission errors

Check the member's role in **Organization → Members**. Some actions (like billing) are limited to Owner/Admin. See [Account & Organization](../settings/account-and-organization.md).

## Reinstallation

If you reinstall within **48 hours**, your data auto-restores. After that, a fresh connection is established.
