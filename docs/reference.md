# Checkout.com integration reference

Package version 1.0.0. Part of [MyBill](https://mybill.com.bd).

## Module contract

- Kind: payment gateway
- Slug: `checkoutcom`
- Class: `Modules\PaymentGateways\Checkoutcom\CheckoutcomGateway`
- Installed path: `modules/payment-gateways/checkoutcom/CheckoutcomGateway.php`

## Features

- `webhooks` — signed webhook notifications

## Settings

- `secret_key` (password), required — Secret Key. Starts with sk_. From Dashboard > Developers > Keys.
- `processing_channel_id` (text) — Processing Channel ID. Starts with pc_. Required on newer (NAS) Checkout.com accounts.
- `webhook_secret` (password) — Webhook Signature Key. Optional. If set, the Cko-Signature header is verified. Payments are re-checked against the API either way.

## Installing

Install this integration from **Admin → App Store** in MyBill. The App Store verifies the package signature and checksum, extracts it, runs a smoke test and rolls back automatically if anything fails.
