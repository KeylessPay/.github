<p align="center">
  <img src="./assets/keylesspay.svg" width="276" alt="KeylessPay">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Public%20launch-Early%202027-6741BD?style=flat&amp;labelColor=32264C" alt="Public launch · Early 2027" />
  <a href="https://keylesspay.io/en/"><img src="https://img.shields.io/badge/Website-31465F?style=flat&amp;logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIyNCIgaGVpZ2h0PSIyNCIgdmlld0JveD0iMCAwIDI0IDI0IiBmaWxsPSJub25lIiBzdHJva2U9IiNmZmYiIHN0cm9rZS13aWR0aD0iMi4yIiBzdHJva2UtbGluZWNhcD0icm91bmQiPjxjaXJjbGUgY3g9IjEyIiBjeT0iMTIiIHI9IjkiLz48ZWxsaXBzZSBjeD0iMTIiIGN5PSIxMiIgcng9IjQiIHJ5PSI5Ii8%2BPHBhdGggZD0iTTMgMTJoMTgiLz48L3N2Zz4%3D" alt="Website KeylessPay" /></a>
  <a href="https://x.com/KeylessPay"><img src="https://img.shields.io/badge/%40KeylessPay-20252D?style=flat&amp;logo=x&amp;logoColor=white" alt="KeylessPay on X" /></a>
</p>

<p align="center">
  <strong>English</strong> · <a href="./README.ru.md">Русский</a> · <a href="./README.uk.md">Українська</a>
</p>

<h1 align="center">Crypto payments, straight to your wallet</h1>

KeylessPay gives merchants a checkout for crypto payments. Customers pay directly to a wallet the merchant controls. KeylessPay tracks transactions on-chain and keeps the store informed as the payment progresses.

## Three ways to accept payments

- **Manual payment link.** Create an invoice and share its checkout link for a one-off sale.
- **Hosted checkout via API.** Create invoices from your backend and send buyers to KeylessPay’s payment page.
- **Your own checkout.** Show payment details in your own interface and keep buyers on your site. Your backend uses the KeylessPay API to manage the invoice and check its status.

**What you’ll need.** Set up the KeylessPay wallet. If you integrate through the API, your backend creates invoices and checks whether they’ve been paid.

## Where the funds go

### What is the store’s wallet?

![Chrome extension](https://img.shields.io/badge/Chrome%20extension-31465F?style=flat&logo=googlechrome&logoColor=white) ![Mobile apps](https://img.shields.io/badge/Mobile%20apps-31465F?style=flat&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIyNCIgaGVpZ2h0PSIyNCIgdmlld0JveD0iMCAwIDI0IDI0IiBmaWxsPSJub25lIiBzdHJva2U9IiNmZmYiIHN0cm9rZS13aWR0aD0iMi4yIiBzdHJva2UtbGluZWNhcD0icm91bmQiPjxyZWN0IHg9IjYuNSIgeT0iMi41IiB3aWR0aD0iMTEiIGhlaWdodD0iMTkiIHJ4PSIyIi8%2BPHBhdGggZD0iTTExIDE4aDIiLz48L3N2Zz4%3D)

You set up the KeylessPay wallet on your device and keep the private keys and recovery phrase. Every invoice gets a separate address from that wallet, so KeylessPay can match the transfer to the right invoice.

<h3 align="center">How a payment works</h3>

<p align="center">
  <picture>
    <source media="(max-width: 600px)" srcset="./assets/payment-flow-en-compact.svg">
    <img src="./assets/payment-flow-en.svg" alt="The store requests an invoice from KeylessPay. The customer pays an address in the store wallet. KeylessPay tracks the payment on-chain. The store backend checks the status through the API or receives a signed webhook.">
  </picture>
</p>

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
