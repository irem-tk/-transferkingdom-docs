# Designer Settings

Open **Settings → Designer**. This tab controls which tools your customers can use in the storefront design editor.

## AI Image Tools

Control the AI-powered image tools available in the designer.

* **AI image tools** — the **master switch**. When off, customers see no AI buttons or suggestions in the designer. The options below depend on it.
* **Image Editor** — lets customers open the full image editor to crop, enhance, and do advanced background removal.
* **Suggest background removal** — suggests removing the background after an upload that looks like it has a solid background.
* **Suggest upscale** — suggests an AI upscale to reach print quality after a low-resolution upload.
* **Auto-open the Image Editor** — opens the editor right away, with background removal pre-selected, when a fully opaque image is uploaded.

<figure><img src="../.gitbook/assets/designer-settings-01-ai-tools.png" alt="The AI Image Tools section"><figcaption>The AI Image Tools section</figcaption></figure>

{% hint style="info" %}
When you change a setting, a **Save** bar appears at the top of the admin. Don't forget to save.
{% endhint %}

## Text & Fonts

Control the Text tool and the fonts offered to customers.

* **Text tool enabled** — when off, customers can't add text in the designer. You can also override this per product.
* **Fonts** — upload your own fonts in TTF, OTF, WOFF, or WOFF2 format (max 5 MB each). Platform fonts (Arial, Helvetica, Times New Roman, Courier New, and many more like Barlow, Bebas Neue, Lobster, Roboto) are always available in the customer picker.

{% hint style="success" %}
A font you upload renders identically in the design preview **and** on the printed product.
{% endhint %}

## Designer Checkout

Customize the order confirmation shown in the storefront designer for gang sheet and DTF products.

* **"Print Anyway" message** — shown when a design has a quality warning (for example, low resolution or overlap). Leave empty to use the default text.
* **Terms message** (optional) — when set, customers must tick this checkbox before adding to cart (for example, to confirm they own the rights to the artwork). Leave empty to hide the terms row.
* **Custom questions** — ask customers questions before they add to cart. Three types are available: **Checkbox**, **Select box**, and **Text input** (up to two per type).
  * For each question, set it **Required**, toggle it **Active**, and enable **"Add answer to order line item"** so the answer appears on the Shopify order.
  * Enter a short **Line item label** (shown as the property name on the order — keep it under about 30 characters).

<figure><img src="../.gitbook/assets/designer-settings-02-custom-questions.png" alt="Designer Checkout custom questions"><figcaption>Designer Checkout custom questions</figcaption></figure>
