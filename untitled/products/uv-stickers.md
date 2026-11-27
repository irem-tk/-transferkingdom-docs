# UV Stickers

Set up a UV sticker product where the customer uploads their own image and chooses a size. The flow is the same as a [Custom DTF Transfer](custom-dtf-transfers.md); the difference is the product (a permanent UV-printed decal) and its pricing.

## 1. Create a theme template

1. In the theme editor, open the template menu and click **Create template**.
2. Name it **`uv-sticker`** and choose **Default product** under **Based on**.
3. Click **Create template**.

## 2. Edit the template

1. Add the **TK Designer Button** block to the **Product information** section.
2. Confirm the theme's **Buy buttons** block is hidden on this template.
3. Set the button label to fit this product (for example, **"Create UV Sticker"**), and adjust the style and colors.
4. Click **Save**.

## 3. Publish the product

1. In the app, open **My Products → Add product** and choose **Custom Product Designer**.
2. In the **Custom Products** list (under **Transfers → UV DTF Stickers**), select the UV sticker product, then click **Select variants & prices**.
3. A UV sticker product has a single **Custom** variant, priced **per square inch**.
   * Because UV printing costs more than DTF, the unit price is higher (for example, $0.14/sq in).
   * This template uses a single flat price (**Single**) instead of a bulk discount.
   * **Cost** is what you pay us; you enter the **Retail price**.
4. Click **Publish**.

<figure><img src="../.gitbook/assets/uv-01-pricing.png" alt="Pricing a UV sticker per square inch"><figcaption>Pricing a UV sticker per square inch</figcaption></figure>

## 4. Assign the template to the product

1. In **Shopify Admin**, open the product page.
2. In the **Theme template** section, choose the **`uv-sticker`** template.
3. Click **Save**. You'll see **"Changes saved"**.

{% hint style="info" %}
UV stickers are permanent decals that can be applied to hard surfaces like metal, wood, glass, and plastic. The customer uploads their image, chooses a size, and places an order.
{% endhint %}
