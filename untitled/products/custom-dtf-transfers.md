# Custom DTF Transfers by Size

Set up a DTF transfer product where the customer uploads their own image and chooses a size. This is a **Custom Products** setup with three stages.

## 1. Create a theme template

1. In the theme editor, open the template menu and click **Create template**.
2. Name it **`custom-dtf`** and choose **Default product** under **Based on**.
3. Click **Create template**.

## 2. Edit the template

1. Add the **TK Designer Button** block to the **Product information** section — customers use it to open the design editor.
2. Confirm the theme's **Buy buttons** block is hidden on this template (customers must upload their image and choose a size first).
3. Set the button's label, style, and colors in the right panel.
4. Click **Save**.

## 3. Publish the product

1. In the app, open **My Products → Add product** and choose **Custom Product Designer**.
2. In the **Custom Products** list (under **Transfers → DTF Transfers**), select the DTF by size product, then click **Select variants & prices**.
3. A DTF by size product has a single **Custom** variant, and the price is **per square inch**.
   * **Cost** is what you pay us; you enter the **Retail price**.
   * When a customer uploads their image on the storefront, the price is calculated automatically based on its size (the storefront shows, e.g., "$0.07/sq in").
   * Optionally add a **bulk discount** — the discount changes what the customer pays, not your cost.
4. Click **Publish**.

<figure><img src="../.gitbook/assets/dtf-01-pricing.png" alt="Pricing a Custom DTF transfer per square inch"><figcaption>Pricing a Custom DTF transfer per square inch</figcaption></figure>

## 4. Assign the template to the product

1. In **Shopify Admin**, open the product page.
2. In the **Theme template** section, choose the **`custom-dtf`** template.
3. Click **Save**. Once you see **"Changes saved"**, the Designer button appears on the product page.

<figure><img src="../.gitbook/assets/dtf-02-assign-template.png" alt="Assigning the custom-dtf template to the product"><figcaption>Assigning the custom-dtf template to the product</figcaption></figure>

{% hint style="success" %}
The customer taps the button, uploads their image, chooses a size, and places an order.
{% endhint %}
