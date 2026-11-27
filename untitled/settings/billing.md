# Billing

Open the app and go to **Billing**. There are three tabs: **Plan**, **Wallet**, and **Payments**.

## Plan

Transfer Kingdom POD is **free**. Installation is free, and you only pay the wholesale production and shipping cost for each order.

* The free plan includes the built-in design editor, DTF transfers by size, the gang sheet builder, and UV stickers.
* Plans are managed through **Shopify Managed Pricing**. The **View all plans in Shopify** button opens the plan page in a new tab, and your choice is reflected here automatically.

## Wallet

The Wallet is your prepaid balance. Wholesale charges are settled from it shortly after each order.

### Balance

* **Available** — what you can spend right now.
* **Held** — reserved for in-flight orders.
* **Total** — your overall balance. The status should be **active**.

<figure><img src="../.gitbook/assets/billing-01-wallet.png" alt="The Wallet tab showing the balance and top-up"><figcaption>The Wallet tab showing the balance and top-up</figcaption></figure>

### Top up & payment methods

1. Enter an amount and click **Top up**. Stripe's secure screen opens; your balance updates automatically once payment completes.
2. Use **Manage payment methods** to add cards through the Stripe Billing Portal.

{% hint style="info" %}
Your card data never touches Transfer Kingdom POD — all card actions happen on Stripe's hosted pages.
{% endhint %}

### Auto-recharge

Automatically refills your wallet when the available balance falls below a threshold. Requires a saved payment method.

1. Check **Enable auto-recharge**.
2. Set the **Recharge amount**, the **Trigger when balance <** threshold, and the **Low-balance alert**.
3. Click **Save settings**.

This keeps your orders from stalling due to an insufficient balance.

### Recent activity

A log of your wallet movements — order settlements, credits, and manual adjustments — with date, type, description, amount, and resulting balance.

## Payments

A summary of your wholesale charges. What you pay is the wholesale production and shipping cost for each POD order, settled from your wallet shortly after the order is received. If the wallet is short, your saved card covers the difference.

* **Summary** — outstanding balance, month-to-date total, and billing period.
* **Invoiceable orders** — filter by **Outstanding**, **Settled**, or **All orders**; see production, shipping, and total for each order.

<figure><img src="../.gitbook/assets/billing-02-payments.png" alt="The Payments tab"><figcaption>The Payments tab</figcaption></figure>

{% hint style="info" %}
If the wallet is short at settlement, your saved card automatically covers the difference (a hybrid charge). Keeping a card on file prevents orders from going on hold.
{% endhint %}

## Plans & membership

New organizations start on the **free** tier. Optional paid plans unlock higher limits for things like connected stores, team members, storage, and export quotas. Plans are billed through Shopify Managed Pricing for embedded-app merchants, and your selection reflects back into the app automatically.

{% hint style="success" %}
Top up your balance in advance and optionally enable auto-recharge so your orders move to production without interruption.
{% endhint %}
