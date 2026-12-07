=== OrcaRail for WooCommerce ===
Contributors: orcarail
Tags: woocommerce, payments, crypto, orcarail, cryptocurrency
Requires at least: 6.4
Tested up to: 6.8
Requires PHP: 8.1
Stable tag: 1.3.0
License: MIT
License URI: https://opensource.org/licenses/MIT

Accept crypto payments on WooCommerce with OrcaRail hosted checkout.

== Description ==

OrcaRail for WooCommerce redirects shoppers to OrcaRail hosted checkout to pay with crypto, then reconciles the WooCommerce order from verified webhooks and a signed return URL.

= Features =

* One-time crypto payments via OrcaRail Payment Intents
* Classic checkout and Checkout Blocks support
* Verified webhooks (`X-Webhook-Signature`)
* Idempotent order status updates
* HPOS / custom order tables compatible
* Fixed merchant-selected token and network

= Not supported in 1.0 =

* Refunds through WooCommerce
* WooCommerce Subscriptions / saved payment methods
* Express wallets (Apple Pay / Google Pay)

= Setup =

1. Install and activate WooCommerce.
2. Install this plugin (official ZIP includes Composer vendor).
3. Open **WooCommerce → Settings → Payments → OrcaRail**.
4. Enter API key, API secret, webhook signing secret, token ID, and network ID.
5. In the OrcaRail dashboard, set the API key webhook URL to the URL shown in the settings description (`/?wc-api=wc_gateway_orcarail&orcarail=webhook`).
6. To test first, open **Go to sandbox** in the OrcaRail dashboard, create a sandbox API key (`ak_test_…`), fill the **Test** fields (key, secret, webhook secret, testnet token and network IDs) and enable **Test mode**. Checkout then runs on testnets with no real funds; an admin notice reminds you while it is on. Disable test mode to go live.

== Installation ==

1. Upload the `orcarail-woocommerce` folder to `/wp-content/plugins/`, or install the release ZIP from GitHub.
2. Activate the plugin through the Plugins screen.
3. Configure OrcaRail under WooCommerce → Settings → Payments.

== Frequently Asked Questions ==

= Does the browser return prove payment? =

No. The return endpoint retrieves the Payment Intent from the OrcaRail API before updating the order. Webhooks are the primary source of truth.

= When does an order become paid? =

OrcaRail keeps a paid Payment Intent `processing` until the store calls `complete`; until then the payment is not final and is never withdrawn. The plugin calls `complete` when the shopper returns to the store, and an hourly WP-Cron job does the same for pending and on-hold orders of the last 7 days whose shopper never came back; only orders whose payment completes change, all others are left alone. The order becomes paid as soon as the payment is confirmed on-chain.

= Where do I see where a payment went? =

When OrcaRail reports the transaction that settled a payment, the order gets a note with it: the merchant's claim of a receiver contract (EVM), or the payment itself when it went straight to the merchant's wallet (Bitcoin, Solana). Payments to an OrcaRail deposit address are withdrawn automatically and get no note.

= How do I test without real funds? =

Enable **Test mode** with the keys of your OrcaRail sandbox organization (`ak_test_…`). Test payments use testnets and can be simulated on the payment page without a wallet. A live store ignores sandbox webhook events, and a store in test mode ignores live ones.

= Can customers choose any token? =

Not in 1.0. The merchant configures one token ID and one network ID in gateway settings.

== Changelog ==

= Unreleased =
* Deprecated: the `legacy` settlement type shown on orders. Only payments made before OrcaRail retired custody carry it; new payments settle non-custodially.

= 1.3.0 =
* Security: an order is completed only when the paid OrcaRail Payment Intent has the order's amount and currency; otherwise the order goes on hold. Webhooks are confirmed by reading the intent from the API and must carry the order key, and a pay link is reused only for the order total it was created for.
* Security: the release zip is built from an explicit list of runtime files, so local environment files, logs and test setup can no longer be packaged.

= 1.2.1 =
* Fix: complete the OrcaRail Payment Intent on return and from an hourly sweep of pending and on-hold orders. Without it, paid orders stayed on-hold and their payments were never final or withdrawable.

= 1.2.0 =
* Security: webhooks must carry the timestamped x-webhook-signature-v2 header; deliveries older than 5 minutes are rejected (replay protection).
* CI: third-party GitHub Actions pinned by commit SHA.

= 1.1.0 =
* Test mode: separate sandbox (ak_test_) credentials, testnet token and network, admin notice, key-prefix validation on save, and webhook livemode checks.

= 1.0.1 =
* Dependencies now install from public Packagist; no private registry credentials required.

= 1.0.0 =
* Initial release: hosted one-time checkout, webhooks, Blocks, HPOS.
