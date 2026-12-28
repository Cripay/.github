<p align="center">
  <a href="https://cripay.app/?utm_source=github&utm_campaign=bio"><img src="https://cripay.app/icon.svg" width="72" alt="Cripay"></a>
</p>

<h3 align="center">Accept crypto straight to your wallet.</h3>

<p align="center">A crypto payment gateway for USDT, USDC and Bitcoin payments, with an API, plugins for WooCommerce and other platforms, and a crypto swap widget for your site.</p>

<p align="center">
  <a href="https://cripay.app/?utm_source=github&utm_campaign=bio">Website</a> ·
  <a href="https://cripay.app/developers">Developers</a> ·
  <a href="https://api.cripay.app/docs">API reference</a> ·
  <a href="https://cripay.app/pricing">Pricing</a> ·
  <a href="https://x.com/cripayapp">X</a>
</p>

Cripay is a crypto payment gateway: get paid in USDT, USDC and BTC with a link, a QR code or an API, straight to your own wallet, for 0.5% per payment. Merchants and developers can also use an embeddable checkout. On a network where you have no wallet of your own, a payment can go to your Cripay Wallet, which is custodial.

**Networks:** USDT, USDC, BTC and other coins on 33 networks, including Solana, BNB Chain, Polygon, Arbitrum, Optimism, Ethereum, Avalanche, Tron, Base, TON and Bitcoin. Full list: [api.cripay.app/v1/currencies](https://api.cripay.app/v1/currencies).

**Pricing:** 0.5% of what each payment receives, from a prepaid fee balance. No monthly fee, no minimum. No Cripay fee or surcharge for the payer; the checkout may ask for a few cents more to tell open payments apart.

### Build with Cripay

| | |
|---|---|
| REST API | `https://api.cripay.app` · OpenAPI at [api.cripay.app/docs](https://api.cripay.app/docs) |
| Test mode | `cpr_test_…` keys, simulate any payment outcome and get the real webhooks |
| Webhooks | HMAC-SHA256 signed, retried with backoff |
| Checkout on your site | [`embed.js`](https://cripay.app/developers) opens the payment in a modal |
| WooCommerce | [Cripay for WooCommerce](https://cripay.app/integrations/woocommerce), a free plugin |
| AI agents | Remote MCP server at `https://api.cripay.app/mcp` |
| Code samples | [cripay.app/integrations](https://cripay.app/integrations) |

### Get paid without an account

Enter an amount, paste your wallet address and share the link: [cripay.app/get-paid](https://cripay.app/get-paid).

Questions: [hello@cripay.app](mailto:hello@cripay.app) · Security: [security.txt](https://cripay.app/.well-known/security.txt)
