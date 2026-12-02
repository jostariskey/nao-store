# Nao

Storefront for Nao, a premium yoga and studio wear brand from Lagos.

A single static page (`index.html`): shoppable lookbook, NGN catalog with category filters, cart drawer, Nigerian checkout with delivery fees by state, and a Paystack payment flow.

## Going live with Paystack

1. In `index.html`, set `CONFIG.PAYSTACK_PUBLIC_KEY` to your `pk_test_...` or `pk_live_...` key.
2. Load `https://js.paystack.co/v1/inline.js` in the page head.
3. Verify every transaction reference on your server (`GET /transaction/verify/:reference` with your secret key) before fulfilling an order.

Until a real key is set, checkout runs a built-in test-mode simulator. Products, prices and contact details are sample content.
