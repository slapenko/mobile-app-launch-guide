# Subscription provider: RevenueCat

Fills in section 5 of the [main guide](../mobile-app-launch-guide.md). For another
provider, copy [subscriptions-template.md](subscriptions-template.md).

## Set up

- [ ] Create **two projects**, dev and prod, so test and real customers stay apart.
- [ ] Add the App Store app: bundle ID, In-App Purchase key, shared secret.
- [ ] Add the product, an **entitlement** (such as `premium`) and a **current
  offering** with a monthly package.
- [ ] Copy RevenueCat's server notification URL into App Store Connect → **App
  Information → App Store Server Notifications**.
- [ ] Put the public SDK key in the app's config, and the secret API key in the
  backend's secret store.

## Webhook (after the backend is deployed)

- [ ] Generate a secret with `openssl rand -hex 32` and put it in the secret store.
- [ ] **Integrations → Webhooks → Add:**
  - Name: `<app>-prod` (only a label)
  - URL: the webhook URL of the deployed backend
  - Authorization header: the secret's **value**, not its name or path
  - Environment: production **and** sandbox, because Apple's reviewers buy in
    the sandbox
  - Events: all
- [ ] Choose **Send test event** and expect **200**. Saving the webhook sends
  nothing by itself. A 401 means the header value is wrong.

## Android

- [ ] Connect Google Play with a service account. Google can take 24-36 hours to
  accept it.

## Store review

- [ ] Grant the reviewer account the entitlement: **Customers → Grant**. Renew it
  before later submissions.
- [ ] Include **Purchase History** in App Privacy, and name RevenueCat in the
  privacy policy.

## Problems and fixes

| Problem | Cause | Fix |
|---|---|---|
| The webhook returns 401 | Wrong header value, extra spaces, or an added `Bearer ` | Copy the secret's value again and paste it as it is |
