<img src="./assets/keylesspay.svg" width="276" alt="KeylessPay">

> [!NOTE]
> **Public launch planned for early 2027.**

**English** · [Русский](./README.ru.md) · [Українська](./README.uk.md)

# Crypto payments, straight to your wallet

KeylessPay gives merchants a checkout for crypto payments. Customers pay directly to a wallet the merchant controls. KeylessPay tracks transactions on-chain and keeps the store informed as the payment progresses.

## Three ways to accept payments

- **Manual payment link.** Create an invoice and share its checkout link for a one-off sale.
- **Hosted checkout via API.** Create invoices from your backend and send buyers to KeylessPay’s payment page.
- **Your own checkout.** Show payment details in your own interface and keep buyers on your site. Your backend uses the KeylessPay API to manage the invoice and check its status.

**What you’ll need.** Set up the KeylessPay wallet. If you integrate through the API, your backend creates invoices and checks whether they’ve been paid. [See the announced assets on the website](https://keylesspay.io/en/) or [follow launch updates on X](https://x.com/KeylessPay).

## Where the funds go

### What is the store’s wallet?

The KeylessPay wallet is available as a Chrome extension and as mobile apps. You set up the wallet on your device and keep the private keys and recovery phrase, which give you control of the funds.

One wallet can provide many receiving addresses. Each invoice gets its own address from that wallet. The customer pays that address directly, and KeylessPay uses it to match the transfer to the right invoice.

<picture>
  <source media="(max-width: 600px)" srcset="./assets/payment-flow-en-compact.svg">
  <img src="./assets/payment-flow-en.svg" alt="The store requests an invoice from KeylessPay. The customer pays an address in the store wallet. KeylessPay tracks the payment on-chain. The store backend checks the status through the API or receives a signed webhook.">
</picture>

## Connect your store

**Integration documentation will be available with the public launch.**

1. **Create an invoice on your backend.** Save the invoice ID with your order. Send the buyer to the hosted link or show the payment details in your own checkout.
2. **Choose how to get payment status.** Either option works on its own:
   - **Signed webhooks.** KeylessPay sends payment updates to your backend. Verify the signature, match the event to the invoice, deduplicate by event ID and ignore older updates.
   - **Invoice status API.** Your backend requests the current invoice status from KeylessPay. You can also use the API alongside webhooks to check the latest state on demand.

> [!IMPORTANT]
> **Fulfil the order only after your backend verifies that the invoice is paid or overpaid.** A buyer returning from checkout, a detected transfer or an underpayment does not confirm an order is ready to fulfil.

**First test payment.** Create and pay an invoice in the test environment, then verify its final status using the option you chose. If you use webhooks, make your test receiver record one event and return an error after processing it. When KeylessPay retries delivery, check that the order is fulfilled only once.

---

We’re building infrastructure that automates crypto payments.

[Website](https://keylesspay.io/en/) · [Follow KeylessPay on X](https://x.com/KeylessPay)
