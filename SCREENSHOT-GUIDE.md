# Screenshot Guide (internal — not published)

This file lives at the repo root (outside `untitled/`), so it does **not** appear in the GitBook site. It's your checklist for capturing screenshots.

## How it works

1. Capture each screenshot below.
2. Save it as a **PNG** with the **exact filename** into:
   `untitled/.gitbook/assets/`
3. Commit & push. The image references are already placed in the pages, so GitBook shows them automatically.

## Tips for clean shots

- Browser zoom **100%**, window ~1440px wide.
- **Hide the "Work with Sidekick" bar** (Shopify) before capturing.
- Crop out unrelated UI; keep the relevant panel centered.
- Mark the key button/field with a **red rectangle** or arrow where helpful.
- Use **demo/test data** — avoid real customer names, emails, order IDs.

## Naming convention

`<area>-NN-<description>.png` — all lowercase, hyphenated.

---

## Shot list

### Getting Started

**install-the-app.md**
- `install-01-app-store-search.png` — App Store search results showing "Transfer Kingdom POD".
- `install-02-permissions.png` — The Install permission dialog ("This app needs access to…").
- `install-03-dashboard.png` — App dashboard with the Getting Started checklist.

**enable-in-theme.md**
- `theme-01-app-embeds.png` — Theme editor **App embeds** panel with **TK Cart Design Links** toggled on.

### Selling Products

**product-types-overview.md**
- `types-01-add-product-chooser.png` — The "What would you like to add?" screen (Create product with your design vs Custom Product Designer).

**product-designer.md**
- `designer-01-create-template.png` — The **Create a template** dialog (name + Based on Default product).
- `designer-02-add-button.png` — Adding the **TK Designer Button** block from the Apps section.
- `designer-03-hide-buybuttons.png` — The template block tree showing **Buy buttons** hidden (eye-off icon).
- `designer-04-assign-template.png` — Shopify Admin product page → **Theme template** dropdown set to the custom template.

**pod-t-shirts.md**
- `pod-01-select-template.png` — POD product template grid with **Create Design & Product** buttons.
- `pod-02-editor.png` — The design editor with artwork placed on the shirt.
- `pod-03-create-product.png` — The **Create Product from Design** panel (title + variant grid).
- `pod-04-publish.png` — The product page with **Publish to Shopify**.

**custom-apparel.md**
- `apparel-01-select-variants.png` — Select variants & prices (color × size matrix with Cost/Retail/Profit).
- `apparel-02-assign-template.png` — Theme template set to `custom-apparel`.

**custom-dtf-transfers.md**
- `dtf-01-pricing.png` — Custom DTF pricing screen (per sq in, Cost/Retail/Profit).
- `dtf-02-assign-template.png` — Theme template set to `custom-dtf`.

**gang-sheets.md**
- `gang-01-pricing.png` — Gang sheet pricing (per inch of height).
- `gang-02-storefront.png` — The product on the storefront (price + highlights).

**uv-stickers.md**
- `uv-01-pricing.png` — UV sticker pricing (per sq in, Single).

**vinyl-stickers.md**
- `vinyl-01-product-options.png` — The **Product options** block settings panel in the theme editor.
- `vinyl-02-pricing.png` — The sticker size tiers (Small/Medium/Large/XLarge/Custom) with prices.

### Orders

**orders/orders-and-fulfillment.md**
- `orders-01-detail.png` — An order detail / status timeline (optional).

### Settings

**app-settings.md**
- `settings-01-general.png` — The General tab (Store Connection, Status: Connected).
- `settings-02-theme-setup.png` — The Theme Setup tab (Designer Button + Cart Design Links sections).
- `settings-03-branding.png` — The Branding tab (logo, accent color, button text color).

**designer-settings.md**
- `designer-settings-01-ai-tools.png` — AI Image Tools section (master switch + options).
- `designer-settings-02-custom-questions.png` — Designer Checkout → Custom questions.

**fulfillment.md**
- `fulfillment-01-defaults.png` — The Defaults (Custom products vs My products, locked provider).
- `fulfillment-02-provider-dropdown.png` — A product's Fulfillment provider dropdown (Default / Transfer Kingdom / Self-fulfill).

**billing.md**
- `billing-01-wallet.png` — The Wallet tab (Balance: Available/Held/Total + Top up).
- `billing-02-payments.png` — The Payments tab (Summary + Invoiceable orders).

---

Total: ~30 screenshots. Start with the 🔴 priority areas (Product Designer + product pages + Install) if you want to go incrementally.
