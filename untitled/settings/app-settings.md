# App Settings

Open the app and go to **Settings**. There are five tabs: **General**, **Theme Setup**, **Branding**, **Designer**, and **Tax**. This page covers all of them except Designer, which has its own page: [Designer Settings](designer-settings.md).

## General

The General tab shows your store's core information and connection status.

* **Store Connection** — shop domain, store name, email, currency, timezone, and scopes. If **Status** shows **Connected**, your store is properly linked.
* **Organization** — your plan, product count, and order count.
* **Shipping Label Sender** — the name printed as the sender ("from") on shipping labels for orders we fulfill. Leave it empty to use the fulfillment provider's name.

<figure><img src="../.gitbook/assets/settings-01-general.png" alt="The General settings tab"><figcaption>The General settings tab</figcaption></figure>

## Theme Setup

This is where you connect the app to your store theme.

<figure><img src="../.gitbook/assets/settings-02-theme-setup.png" alt="The Theme Setup tab"><figcaption>The Theme Setup tab</figcaption></figure>

### Designer Button (product pages)

The **"Create Gang Sheet"** button lives on your product pages as a theme app block.

1. Click **Open Theme Editor**.
2. Select the **Product pages** template from the top navigation.
3. In the left sidebar, click **Add block** inside the product information section, then choose **TK Designer Button** under **Apps**.
4. Optionally customize the button label, style, colors, and new-tab behavior.
5. Click **Save**.

{% hint style="info" %}
The button only appears on products published from the Transfer Kingdom POD "Add Product" flow — those products carry the metafields the block needs to know which designer to open.
{% endhint %}

### Cart Design Links (app embed)

Powers the post-purchase design experience in the cart. Click **Enable in Theme Editor**, then **Save**. See [Enable the App in Your Theme](../getting-started/enable-in-theme.md) for details.

### Cart Compatibility

The app automatically analyzes your theme's cart code to verify the design links can attach to each cart line. Most themes work out of the box.

### Manual integration (who needs it)

For most stores the automatic setup is enough and you can skip this. But if you use an older **Vintage** theme, or the system couldn't auto-detect your theme's cart code (**Cart Compatibility** shows **Unknown**), the design links may not appear in the cart. In that case:

1. In your theme's code editor, create a new snippet named **`tk-cart-design-links.liquid`** and paste the code shown on screen.
2. Add the **render** line inside the cart line-item loop in your cart template.

Use the **Copy** buttons on screen to copy the code. Prefer not to edit code? Send the code to support and we'll set it up for you.

### Checkout pricing & Quantity check

Two toggles that protect pricing accuracy:

* **Checkout pricing** — when **on**, products with options are re-priced at checkout based on the options the customer selected; when **off**, lines keep the catalog price.
* **Quantity check** — when **on**, priced lines below the set minimum quantity, or off the step rule, are blocked — preventing mispriced orders.

## Branding

Customize the look of the storefront designer to match your brand. These settings override your organization defaults.

* **Upload store logo** — PNG, JPEG, WebP, or SVG (max 2 MB).
* **Accent color** — leave blank to inherit your theme color.
* **Button text color** — leave blank for white.
* **Logo variant** — Auto (pick by background), Dark logo, or Light logo.

<figure><img src="../.gitbook/assets/settings-03-branding.png" alt="The Branding tab"><figcaption>The Branding tab</figcaption></figure>

## Tax

Enter your organization-level tax details. These apply to every store on the account.

* **Tax ID**, **VAT number**, and billing address (Address, City, State, Postal code, Country).
* **Exemption certificates** — upload your resale/exemption certificate here.

{% hint style="warning" %}
Certificates are reviewed by Transfer Kingdom and are **not** auto-approved.
{% endhint %}
