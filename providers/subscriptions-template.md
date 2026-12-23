# Subscription provider: <name>

Copy this file to `subscriptions-<name>.md` and replace every `<...>`. It fills in
section 5 of the [main guide](../mobile-app-launch-guide.md).
See [subscriptions-revenuecat.md](subscriptions-revenuecat.md) for a finished example.

## Choose the approach

| Approach | What you build yourself |
|---|---|
| Subscription service (RevenueCat, Adapty, Qonversion, ...) | The paywall and a webhook handler |
| Directly on StoreKit and Google Play Billing | Also purchase validation, renewals, refunds, grace periods and restore, for each store |

- [ ] Choice, price and why: `<...>`
- [ ] Before relying on a web payment provider (Stripe, Paddle, ...) for digital
  features, check both stores' current payment rules for each country you sell in.

## Set up

- [ ] Separate dev and prod: `<...>`
- [ ] Connect the App Store (which keys it needs): `<steps>`
- [ ] Connect Google Play (service account, waiting time): `<steps>`
- [ ] Products, and what a purchase unlocks: `<...>`
- [ ] Store server notifications go to: `<URL>`
- [ ] Public key in the app's config, secret key in the secret store: `<...>`

## Server notifications or webhook

- [ ] URL: `<...>`
- [ ] How the backend checks that the sender is real (signature or shared secret): `<...>`
- [ ] Sandbox events are accepted too, because Apple's reviewers buy in the sandbox.
- [ ] Repeated and out-of-order events are handled safely.
- [ ] How to send a test event, and the expected answer: `<...>`

## These must work before release

- [ ] Buy, restore, cancel, expire, refund, and a failed renewal payment
- [ ] The same user signed in on a second device

## Store review

- [ ] How to give the reviewer account the paid features without paying: `<...>`
- [ ] What the provider collects, for App Privacy, Data safety and the privacy
  policy: `<...>`

## Problems and fixes

| Problem | Cause | Fix |
|---|---|---|
| `<...>` | `<...>` | `<...>` |
