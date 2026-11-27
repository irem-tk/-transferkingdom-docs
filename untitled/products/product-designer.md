# The Product Designer

The built-in designer is the browser-based canvas your customers use to personalize products on your storefront. This page explains how it works and how to enable it.

{% hint style="info" %}
The designer is used by **Custom Products** (customer designs). For **POD Products**, you design in the editor instead — see [POD T-Shirts](pod-t-shirts.md). For the difference, see [Product Types Overview](product-types-overview.md).
{% endhint %}

## How customers use it

1. On the product page, the customer taps the **designer button** (for example, "Design" or "Create Gang Sheet").
2. The designer opens. They **upload artwork** or pick from the gallery, and can crop, remove backgrounds, and upscale with the AI tools (if enabled).
3. They position and size the design within the print area.
4. They choose product options (size, color, sheet height, etc.).
5. They add to cart and check out. The design preview and "Edit" link follow the item into the cart.

## Product-specific designers

* **Gang sheet designer** — upload multiple images and auto-pack them onto a single sheet; the price is calculated by sheet height.
* **DTF / UV sticker designer** — upload one image and choose a size; the price is calculated per square inch.
* **Apparel designer** — place artwork on front, back, and sleeves within each print area.

## Artwork guidelines

* Use **high-resolution** files — the AI upscale can help, but start as large as possible.
* **PNG with transparency** is best for cutouts and stickers.
* Keep important elements inside the safe area shown on the canvas.

## Enabling the designer (per product)

Unlike a one-time switch, each **Custom product** needs a dedicated product template so the designer button shows and the native "Add to cart" is hidden. The full flow is:

1. In the theme editor, **create a product template** (for example, `custom-dtf`), based on **Default product**.

<figure><img src="../.gitbook/assets/designer-01-create-template.png" alt="Creating a new product template in the theme editor"><figcaption>Creating a new product template in the theme editor</figcaption></figure>

2. Add the **TK Designer Button** block (under **Apps**) to the product information section.

<figure><img src="../.gitbook/assets/designer-02-add-button.png" alt="Adding the TK Designer Button block from the Apps section"><figcaption>Adding the TK Designer Button block from the Apps section</figcaption></figure>

3. **Hide the theme's native Buy buttons** block on this template — customers must design first.

<figure><img src="../.gitbook/assets/designer-03-hide-buybuttons.png" alt="The Buy buttons block hidden in the template"><figcaption>The Buy buttons block hidden in the template</figcaption></figure>

4. Optionally set the button label, style, and colors. **Save**.
5. In **Shopify Admin → the product → Theme template**, assign the template you created and **Save**.

<figure><img src="../.gitbook/assets/designer-04-assign-template.png" alt="Assigning the custom template to the product in Shopify Admin"><figcaption>Assigning the custom template to the product in Shopify Admin</figcaption></figure>

{% hint style="warning" %}
If you remove the TK Designer Button block, or don't assign the template to the product, customers won't be able to customize it. If the button is missing, see [Troubleshooting](../reference/troubleshooting.md).
{% endhint %}

Each product type has its own step-by-step page under **Selling Products** — start there for the exact walkthrough.

## Products that use preset options instead

Some products (like vinyl stickers) don't use the full designer — they use the **Product options** block, where the customer picks from preset sizes. See [Vinyl Stickers](vinyl-stickers.md).
