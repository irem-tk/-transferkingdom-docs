# Vinyl Stickers (Preset Sizes)

Set up a Custom Vinyl Sticker product where customers order by choosing from **preset size options**. Unlike the designer-based products, this one uses the **Product options** block — the customer picks a size rather than designing.

## 1. Create a theme template

1. In the theme editor, open the template menu and click **Create template**.
2. Name it **`custom-sticker`** and choose **Default product** under **Based on**.
3. Click **Create template**.

## 2. Add the Product options block

1. In the **Product information** section, add the **Product options** block (instead of the Designer Button). This block presents options like size to the customer.
2. Confirm the theme's **Buy buttons** block is hidden on this template.
3. Configure the block in the right panel:
   * **Heading** — an optional title above the options.
   * **Button label** — the add-to-cart button text.
   * **Show price** — displays the price.
   * **After adding to cart** — Open the cart, Go to the cart page, or Stay on the product page.
   * **Hide the theme's variant picker and add to cart** — hides the native controls so only your options show.
   * **Theme controls to hide** — advanced: CSS selectors for theme elements to hide (one per line).
4. Click **Save**.

<figure><img src="../.gitbook/assets/vinyl-01-product-options.png" alt="The Product options block settings in the theme editor"><figcaption>The Product options block settings in the theme editor</figcaption></figure>

{% hint style="info" %}
If another user recently changed the theme, an **Override recent theme customizations** prompt may appear. Click **Override and save changes** to keep your edits.
{% endhint %}

## 3. Publish the product

1. In the app, open **My Products → Custom Products** and select the **Custom Vinyl Stickers** product. This is a **CUSTOM** type product with preset size variants.
2. Click **Select variants & prices**.
3. Price each sticker size — for example **Small 2"**, **Medium 3"**, **Large 4"**, **XLarge 5"**, and a **Custom Size**.
   * Each size's **Cost** is fixed; you set **Your selling price**, and **Profit** shows the difference.
4. Click **Publish**.

<figure><img src="../.gitbook/assets/vinyl-02-pricing.png" alt="Pricing the preset sticker sizes"><figcaption>Pricing the preset sticker sizes</figcaption></figure>

## 4. Assign the template to the product

1. In **Shopify Admin**, open the product page.
2. In the **Theme template** section, choose the **`custom-sticker`** template.
3. Click **Save**.

The size options now appear on the product page. The customer picks a size and adds it to the cart.
