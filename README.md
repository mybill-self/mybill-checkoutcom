# Checkout.com for MyBill

Cards and local methods through a Checkout.com Hosted Payments Page, so no card details reach your server. Every payment is confirmed with a server-side status check.

This is the official Checkout.com payment gateway for [MyBill](https://mybill.com.bd), the self-hosted billing and hosting-automation platform. Install it from **Admin → App Store** inside MyBill; you do not need to download anything by hand.

- Checkout.com website: https://www.checkout.com
- Checkout.com API documentation: https://www.checkout.com/docs/payments/accept-payments/accept-a-payment-on-a-hosted-page

## What it does

- Signed webhook notifications

## Supported currencies

USD, EUR, GBP, CAD, AUD, NZD, CHF, SEK, NOK, DKK, PLN, CZK, AED, SAR, QAR, KWD, BHD, EGP, SGD, HKD, JPY, MYR, ZAR, BRL and MXN

## Installing

1. In MyBill, open **Admin → App Store**.
2. Find **Checkout.com** and press **Install**.
3. Enter your admin password to confirm.
4. Configure it under the matching Setup page and enter the Checkout.com credentials below.

## Configuration

### Settings this integration needs

| Setting | Type | Required |
| --- | --- | --- |
| Secret Key | password | Yes |
| Processing Channel ID | text | No |
| Webhook Signature Key | password | No |

- **Secret Key** — Starts with sk_. From Dashboard > Developers > Keys.
- **Processing Channel ID** — Starts with pc_. Required on newer (NAS) Checkout.com accounts.
- **Webhook Signature Key** — Optional. If set, the Cko-Signature header is verified. Payments are re-checked against the API either way.

## Requirements

- MyBill 1.0.50 or newer
- A licensed MyBill installation

## Version

Current release: **1.0.0**. See [CHANGELOG.md](CHANGELOG.md) and the [Releases](https://github.com/mybill-self/mybill-checkoutcom/releases) page.

## Support

This package is maintained by the MyBill team. For help, see https://mybill.com.bd or contact MyBill support.

## Licence

Proprietary. The published package is distributed in encoded form and requires a valid MyBill licence to run. All rights reserved.
