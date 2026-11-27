# Product Types Overview

Before you create products, it helps to understand the two models Transfer Kingdom POD supports. The model determines who designs the product and how you set it up.

## POD Products vs. Custom Products

| | **POD Products** | **Custom Products** |
| --- | --- | --- |
| Entry point | **Create product with your design** | **Custom Product Designer** |
| Who designs | **You**, in the editor | **Your customer**, on the storefront |
| Needs a theme template | No (uses the native product page) | **Yes** (a dedicated `custom-…` template) |
| Customer action | Picks a color and size, then buys | Designs first, then buys |
| Example | A ready-made t-shirt you designed | A DTF transfer where the customer uploads art |

When you click **Add product** in **My Products**, you choose one of these two cards.

<figure><img src="../.gitbook/assets/types-01-add-product-chooser.png" alt="Choosing between POD Products and Custom Product Designer"><figcaption>Choosing between POD Products and Custom Product Designer</figcaption></figure>

## How customer-designed products work

Custom products use one of two theme blocks, depending on the product:

* **TK Designer Button** — opens the full design editor. Used for DTF transfers, gang sheets, UV stickers, and custom apparel. The customer uploads/arranges artwork.
* **Product options** — presents preset choices (like size). Used for products such as vinyl stickers, where the customer picks from fixed options rather than designing.

{% hint style="info" %}
For every custom product, the theme's native **Buy buttons** block is hidden on the dedicated template, because the customer must design (or choose options) first and add to cart through the app.
{% endhint %}

## Pricing at a glance

| Product | Model | Pricing unit |
| --- | --- | --- |
| POD T-Shirt | POD (you design) | Per color/size variant |
| Custom Apparel | Custom (customer designs) | Per color/size variant |
| Custom DTF Transfer | Custom | Per square inch |
| UV Sticker | Custom | Per square inch |
| Gang Sheet | Custom | Per inch of sheet height |
| Vinyl Sticker | Custom (product options) | Preset size tiers |

## The three stages for a custom product

Every customer-designed product follows the same pattern:

1. **Create a dedicated theme template** (for example, `custom-dtf`) and add the right block to it.
2. **Publish the product** from the app and set pricing.
3. **Assign the template to the product** in Shopify Admin so the designer/options appear.

The product pages that follow walk through each type.
