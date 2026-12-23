# Launching a new mobile app: step-by-step guide

The steps to take a new app to the App Store and Google Play, in an order that
avoids waiting. Last checked December 2026.

- Replace `<app>`, `<domain>`, `<bundle-id>` and other `<...>` values.
- Steps marked **(once)** are done once per account or Mac, not per app.
- This file works for any provider. Provider steps are in [`providers/`](providers/):

  | | Ready guide | Template for another provider |
  |---|---|---|
  | Cloud | [AWS](providers/cloud-aws.md) | [cloud-template.md](providers/cloud-template.md) |
  | Subscriptions | [RevenueCat](providers/subscriptions-revenuecat.md) | [subscriptions-template.md](providers/subscriptions-template.md) |

- Build commands are for Flutter; section 7 has a place for other frameworks.
- Store menus move often. If one isn't where this says, search the console for
  the bold term.
- **Never put secrets in these files.** Keys and passwords go in the password
  manager.

## Contents

0. [Start these first (they take days)](#0-start-these-first-they-take-days)
1. [Decide the permanent things](#1-decide-the-permanent-things)
2. [Accounts](#2-accounts)
3. [Domain, website and email](#3-domain-website-and-email)
4. [Backend in production](#4-backend-in-production)
5. [Subscriptions](#5-subscriptions)
6. [iOS signing and the upload key](#6-ios-signing-and-the-upload-key)
7. [Build and upload iOS](#7-build-and-upload-ios)
8. [Test on a real phone](#8-test-on-a-real-phone)
9. [Submit to the App Store](#9-submit-to-the-app-store)
10. [Android (Google Play)](#10-android-google-play)
11. [After launch](#11-after-launch)
12. [Common problems and fixes](#12-common-problems-and-fixes)
13. [Copy-paste checklist](#13-copy-paste-checklist)

---

## 0. Start these first (they take days)

Waiting on these is what delays a launch, so start them on day one, in parallel.

| What | Typical wait | Section |
|---|---|---|
| Apple Developer Program enrollment | 1-2 days | 2 |
| Apple Paid Apps agreement, bank and tax | a few days | 2 |
| Apple Small Business Program (15% fee instead of 30%) | days | 2 |
| Google Play account and identity check | a few days | 2 |
| Google Play closed test: 12 testers for 14 days (new personal accounts) | 14+ days | 10 |
| Cloud quota increases, especially AI models | days to weeks | 4 |
| Permission to email real users, if the email service starts in a sandbox | about a day, sometimes more | 4 |
| Name and trademark check | varies | 1 |

## 1. Decide the permanent things

These can't be changed later, or are painful to change.

- [ ] **App name.** Check that it's free on the App Store, on Google Play, as a
  domain, and as a trademark. Do this before writing much code: renaming
  everything later is a lot of work.
- [ ] **Bundle ID / Android application ID**, for example
  `com.<company>.<app>`. Use the same one for both stores. It's permanent after
  the first upload.
- [ ] **A separate dev ID**, for example `com.<company>.<app>.dev`, so dev and
  store builds install side by side.
- [ ] **SKU** in App Store Connect. Permanent, but only you see it.
- [ ] **Subscription product ID**, for example `premium_monthly`. It can never
  be changed or reused.
- [ ] **iPhone only, or iPad too?** You can add iPad later, but you can't remove
  it after release. iPad support also needs iPad screenshots.
- [ ] **Version numbers.** Start the public release at `1.0.0`. The build number
  must go up with every upload; using the git commit count works well.

Choose the providers too. They can be changed later, but it takes work:

| Need | Options, for example | This app uses |
|---|---|---|
| App framework | Flutter, React Native, native | `<...>` |
| Cloud | AWS, Google Cloud, Azure, Firebase, Supabase | `<...>` |
| Subscriptions | RevenueCat, Adapty, direct store billing, none | `<...>` |
| Domain and DNS | Cloudflare, Route 53, any registrar | `<...>` |
| Email to users | the cloud's own service, Postmark, Resend | `<...>` |
| Support mailbox | Cloudflare Email Routing, Google Workspace | `<...>` |
| AI models, if any | direct API, through the cloud, a router such as OpenRouter | `<...>` |

- [ ] For each provider without a guide in `providers/`, copy the template and fill
  it in.

## 2. Accounts

### Apple
- [ ] **(once)** Use a dedicated developer Apple Account, not your personal one.
  Add your phone as a trusted number.
- [ ] **(once)** Enroll in the Apple Developer Program, $99 a year:
  https://developer.apple.com/programs/enroll/. An individual enrollment shows
  your own name as the seller.
- [ ] **(once, to sell anything)** App Store Connect → **Business**: accept the
  **Paid Apps** agreement, then add the bank account, tax form and contacts. Wait
  for **Active**. Subscriptions can't be tested or sold before that.
- [ ] **(once)** Apply for the **App Store Small Business Program**.

### Google
- [ ] **(once)** Register for Play Console, $25 one time:
  https://play.google.com/console/signup
- [ ] **(once, new personal accounts)** Verify a **physical** Android phone (Android
  10 or later, not rooted) with the Play Console mobile app. An emulator doesn't
  count: [rules](https://support.google.com/googleplay/android-developer/answer/14316361).
- [ ] **(once, to sell anything)** Set up the payments profile, merchant account,
  bank account and tax info. This makes your full address public: see
  "What the stores publish about you" below first.

### What the stores publish about you

Both stores collect your address privately. What they **show** differs
(checked December 2026):

| Case | Shown publicly |
|---|---|
| Google Play, personal account, free app | Legal name, country, developer email |
| Google Play, monetized | The same, plus your **full address** |
| Google Play, organization account | Organization name, phone and email; full address if monetized |
| App Store, outside the EU | Seller name; no address, even with subscriptions |
| App Store in the EU, as a "trader" | Address **or P.O. Box**, phone, email |

- [ ] **(once)** Decide this **before** registering for Play Console. To keep a
  home address private, launch Android free: answer **no** to the monetization
  question and don't create a merchant account. Some developers report that the
  address stayed visible after switching from yes to no (forum posts, not
  official policy).
- Monetized means subscriptions and in-app purchases too, not only a paid
  download. Forum answers say ads also count.
- [ ] **EU trader status on the App Store:** Apple asks everyone to declare whether
  they're a trader, even if the app isn't sold in the EU. That's your own
  assessment, but selling a subscription makes it likely. A trader's contact
  details are shown only in the EU, so not selling there keeps them private. A
  P.O. Box needs proof that it's yours.
- If you register a company, don't use your home address for it: the company's
  address may be published instead.

Rules: [Google](https://support.google.com/googleplay/android-developer/answer/13634081?hl=en),
[Apple](https://developer.apple.com/help/app-store-connect/manage-compliance-information/manage-european-union-digital-services-act-trader-requirements/).

### Others
- [ ] **(once)** The cloud provider. Decide whether the app gets its own account or
  project: quotas are often shared by everything in one account.
- [ ] **(once)** The subscription provider, if the app has subscriptions.
- [ ] **(once)** The domain registrar, DNS and email forwarding.
- [ ] Turn on two-factor sign-in everywhere, and save the recovery codes in the
  password manager.

## 3. Domain, website and email

Apple needs working privacy policy and support pages before review.

- [ ] Buy the domain and turn on auto-renew.
- [ ] Publish these pages:
  - home
  - `/privacy/`: name every third party that gets user data, such as the
    subscription, analytics and AI providers
  - `/terms/`: needed for subscriptions (renewal, cancellation, refunds, limits)
  - `/support/`: how to contact you
  - `/delete-account/`, if users can create accounts: how to request deletion of the
    account and its data. Google Play requires a web link for this **as well as**
    deletion inside the app, and the page must name the app or developer
- [ ] Set up the HTTPS certificate and the DNS record for the site (steps in the
  cloud provider's file). If your DNS provider also proxies traffic, turn that off
  for certificate validation records.
- [ ] Set up email forwarding for `support@<domain>`, and send it a test message.
- [ ] Open every page on a phone using mobile data, not your Mac (see section 12).

## 4. Backend in production

Follow the cloud provider's file ([AWS](providers/cloud-aws.md), or your copy of
the [template](providers/cloud-template.md)). Whatever the provider, all of this must
be true before launch:

- [ ] An **alert email** and a **monthly budget** are set, and the alert address is
  confirmed.
- [ ] **Sign-up emails** reach real users: the domain is verified, and the email
  service is out of any sandbox or test mode.
- [ ] **You checked the real quotas, not the documented defaults.** New accounts can
  be set far below them.
- [ ] **Each AI model answered one real call** from the prod account, before you
  design around it.
- [ ] Prod secrets are in the provider's secret store, not in the code or the app.
- [ ] Database backups are on.
- [ ] Prod was deployed from a clean tree, with everything committed and tests passing.
- [ ] After the deploy:
  - it finished and no alarms are firing
  - the API refuses a request with no sign-in (401)
  - all website pages load over HTTPS

## 5. Subscriptions

Skip this section if the app sells nothing.

### In App Store Connect
- [ ] Create the app record first (section 6).
- [ ] **Monetization → Subscriptions:** create a group, then the subscription with
  its product ID, duration, price, countries, display name and description.
- [ ] Add a **review screenshot** of the paywall. The status should become
  **Ready to Submit**.
- [ ] **Users and Access → Integrations → In-App Purchase:** create a key for
  the subscription provider. The `.p8` downloads only once. This is a different key
  from the upload key in section 6.
- [ ] Create sandbox testers under **Users and Access → Sandbox**.

### In the subscription provider
- [ ] Follow its file ([RevenueCat](providers/subscriptions-revenuecat.md), or your
  copy of the [template](providers/subscriptions-template.md)).
- [ ] Dev and prod are separate, so test and real customers stay apart.
- [ ] The backend receives purchase events, checks the sender, and accepts sandbox
  events as well, because Apple's reviewers buy in the sandbox.
- [ ] A test event reaches the prod backend and returns **200**.

### What the paywall must show (Apple guideline 3.1.2)
- [ ] Title, price, period and "renews automatically until cancelled"
- [ ] A **Restore Purchases** button
- [ ] Links to the Terms of Use and Privacy Policy

## 6. iOS signing and the upload key

Do all of this **before** the first build. Each missing piece fails the build or
the upload separately.

1. [ ] **Register the bundle ID:**
   https://developer.apple.com/account/resources/identifiers
   → **+** → App IDs → App → explicit ID. Leave In-App Purchase on.
2. [ ] **Create the app record:** App Store Connect → Apps → **+** → New App.
3. [ ] **(once per Mac)** Xcode → Settings → **Accounts** → **+**: sign in with the
   developer account. Check that the **paid team** is listed, not only
   "Personal Team".
4. [ ] **(once per team) Register at least one iPhone:**
   https://developer.apple.com/account/resources/devices/add. A new team can't
   sign without one, even for an App Store build. Seeing the UDID in Xcode or
   Finder doesn't register the phone: you must finish with **Register** on
   Apple's site. To read the UDID:

   ```bash
   xcrun devicectl list devices --json-output /tmp/devices.json >/dev/null
   jq -r '.result.devices[] | [.deviceProperties.name, .hardwareProperties.udid] | @tsv' /tmp/devices.json
   ```

5. [ ] **(once) App Store Connect API key, for uploads:**
   https://appstoreconnect.apple.com/access/integrations/api
   - The first time, choose **Request Access** and accept the terms.
   - **Team Keys → Generate API Key**, with **Developer** access.
   - Download the `.p8` (only once) and note the **Key ID** and **Issuer ID**.
   - Put the file where Apple's upload tool looks for it:

   ```bash
   mkdir -p ~/.appstoreconnect/private_keys
   mv ~/Downloads/AuthKey_<KEY_ID>.p8 ~/.appstoreconnect/private_keys/
   ```

   - Save a copy of the `.p8` in the password manager.
   - Put the two IDs in a gitignored file in the project, such as `.asc.env`.

6. [ ] Set the release bundle ID and team ID in the project. In Flutter, an
   `.xcconfig` file under `ios/Flutter/` works well.

## 7. Build and upload iOS

### Before building
- [ ] The app points at **prod**.
- [ ] The app icon is final, and the **launch screen** isn't the framework's
  default placeholder.
- [ ] The version is right: `1.0.0` for a first release. It must match the version
  in App Store Connect.
- [ ] Built with an Xcode and SDK that Apple still accepts (Xcode 26 or later as of
  December 2026): https://developer.apple.com/news/upcoming-requirements/
- [ ] Permission texts (camera, photos, location) explain why the app asks.
- [ ] If personal data goes to a third party, **including an AI provider**, the app
  says so and asks permission first (guideline 5.1.2).
- [ ] If the main sign-in uses Google, Facebook or similar, the app also offers a
  privacy-friendly option such as Sign in with Apple (guideline 4.8 lists the
  exact rules and exceptions).
- [ ] Third-party SDKs on
  [Apple's list](https://developer.apple.com/support/third-party-SDK-requirements/)
  include their privacy manifest. Updating them is usually enough.
- [ ] `ITSAppUsesNonExemptEncryption` is set in `Info.plist`, so Apple doesn't ask
  about encryption on every upload. `false` is right only if the app uses just
  standard or exempt encryption, such as HTTPS.
- [ ] Tests pass and everything is committed.

### Build and upload
Bump the version, commit and tag first. Don't commit between building and uploading
if the build number comes from the commit count.

Flutter:

```bash
flutter build ipa --release --export-method app-store \
  --build-name=1.0.0 --build-number="$(git rev-list --count HEAD)"
xcrun altool --upload-app -t ios -f build/ios/ipa/*.ipa \
  --apiKey <KEY_ID> --apiIssuer <ISSUER_ID>
```

Another framework: `<build command that makes a signed App Store .ipa>`, then the
same `xcrun altool` upload. For a native app, Xcode's **Product → Archive →
Distribute App** does both.

- If macOS asks for keychain access for `codesign`, enter the Mac login password
  and choose **Always Allow**.
- Look for `UPLOAD SUCCEEDED with no errors`.
- **No API key?** Drag the `.ipa` into Apple's free **Transporter** app.
- Processing usually takes 10-30 minutes. Then the build appears in the
  TestFlight tab, even if you don't use TestFlight for testers.

## 8. Test on a real phone

You can skip outside testers, but don't skip this. Add yourself as an **internal
tester** in TestFlight; it needs no Apple review.

- [ ] Create an account. The confirmation email arrives.
- [ ] Use the app's main feature from start to finish.
- [ ] Buy the subscription (free in TestFlight) and check that it unlocks.
- [ ] Restore purchases.
- [ ] Delete a throwaway account inside the app. Apple requires in-app deletion if
  users can create accounts.
- [ ] Check the backend logs and alarms afterwards.

## 9. Submit to the App Store

- [ ] **Version** on the page matches the build exactly.
- [ ] **Text:** name (30 characters), subtitle (30), keywords (100), description,
  promotional text (170).
- [ ] **URLs:** support, marketing, privacy policy.
- [ ] **Category, age rating and countries.**
- [ ] **Name and subtitle** carry the main search words (Apple indexes them), so the
  keywords field repeats neither: e.g. `<App>: <what it does>`.
- [ ] **Copyright:** `<year> <legal name on the developer account>`, without ©.
- [ ] **Content rights** (App Information): "No third-party content" unless you show
  licensed content.
- [ ] **Screenshots** for the required iPhone size. The first three show in search
  results. Use made-up data and a clean status bar. The required slot is
  "iPhone with Dynamic Island (medium display)", **1206 × 2622** (or 1179 × 2556);
  1320 × 2868 is refused there. PNG without an alpha channel. Captions must be
  drawn into the image. The header/search-results art above them is optional, and so
  is an app preview video (886 × 1920, 15–30 s for that slot).
- [ ] **Price:** choose $0.00 for a free app with subscriptions.
- [ ] **App Privacy** answers match what the app and its SDKs collect. Include
  Purchase History if you sell subscriptions through a provider. The privacy policy
  URL is entered on this page too. Tick only the types you collect (check against the code: it's easy to
  tick Phone Number by mistake), **Set Up** each one, then **Publish**: saving isn't
  enough.
- [ ] **Subscriptions:** the description includes the terms and a Terms of Use link.
- [ ] **Reviewer account:**
  1. Create it in the **prod** app, using an address such as
     `you+<app>-review@...`.
  2. Give it the paid features in the subscription provider, so reviewers see
     them. Renew it before later submissions.
  3. Put its email and password in **App Review Information** only, never in git.
- [ ] **Review notes:** how to sign in, how to try the main feature, where the paid
  features are, and where account deletion is.
- [ ] **Select the build.**
- [ ] **Attach the subscription** on the version page, under **In-App Purchases and
  Subscriptions**, not on the In-App Purchases page (that one is for one-time
  purchases). The first subscription must go in with an app version **and its
  subscription group**: the submission lists three items (version, group,
  subscription). An old draft that holds only the subscription fails with "must be
  submitted with its subscription group" / "add an app version"; add the version and
  the group to it (each page's **Add for Review**) and submit it from **App Review**.
- [ ] Choose manual or automatic release, then **Submit for Review**.

## 10. Android (Google Play)

A **personal** Play account created after November 13, 2023 must run a closed test
with **12 testers for 14 days in a row** before it can publish
([rules](https://support.google.com/googleplay/android-developer/answer/14151465)).
Start looking for testers early, and find a few extra: someone who opts out and
back in starts their 14 days again.

- [ ] Create an **upload key**. Keep the file and passwords in the password manager,
  and never commit them.

  ```bash
  keytool -genkeypair -v -keystore ~/<app>-upload.jks -storetype PKCS12 \
    -keyalg RSA -keysize 2048 -validity 10000 -alias upload
  ```

- [ ] Set the target API level Google requires: Android 16 (API 36) as of December
  2026, and it usually rises every August
  ([current rule](https://support.google.com/googleplay/android-developer/answer/11926878)).
- [ ] Build the signed bundle (`.aab`). Flutter: `flutter build appbundle --release`
  with the same `--build-name` and `--build-number` options as iOS.
- [ ] Play Console → **Create app**, then upload to **Internal testing** and accept
  **Play App Signing**.
- [ ] Fill in the store listing and **App content**: privacy policy, app access
  (reviewer account), ads, content rating, target audience, data safety (including
  the account deletion link).
- [ ] Prepare the listing graphics: icon 512 × 512, feature graphic 1024 × 500 without
  transparency, and 2-8 phone screenshots (at least four, 1080 px or larger, is
  better). The short description has an 80-character limit.
- [ ] Subscriptions can be created only **after** the first upload. Add the product,
  activate its base plan, and add license testers.
- [ ] Connect Google Play to the subscription provider. Allow a day or two: a new
  service account can take 24-36 hours to work.
- [ ] Promote the build to **Closed testing** and send the opt-in link. The 14 days
  start once 12 people have opted in.
- [ ] Apply for production access. Google asks about the test and the feedback you got,
  so keep notes. The review usually takes up to 7 days. Then release.

## 11. After launch

- [ ] Push the release commit and tag.
- [ ] Add the store links to the website.
- [ ] Watch alarms, costs and throttling every day for the first week.
- [ ] Put renewals in the calendar: Apple Developer Program, Paid Apps agreement,
  domain, and the reviewer account's paid access.

## 12. Common problems and fixes

Provider problems are in the `providers/` files.

| Problem | Cause | Fix |
|---|---|---|
| `No Account for Team "..."` | Xcode isn't signed in to the paid team | Xcode → Settings → Accounts → add the developer account |
| `Your team has no devices from which to generate a provisioning profile` | No iPhone registered on Apple's site | Register the UDID (section 6, step 4) |
| `No profiles for '<bundle-id>' were found` | Usually a side effect of one of the two above | Fix that one first |
| App Store Connect API page says permission is required | API access was never requested | Choose **Request Access** |
| The store page says 1.0 but the build is 0.2.0 | The version wasn't bumped before building | Bump the version, commit, rebuild, upload again |
| The build warns about a placeholder launch image | The framework's default launch image | Replace it before building |
| The website works on the phone but not on the Mac | The Mac or router cached the old "not found" answer | Run the command below, or wait about 30 minutes |
| Apple sign-in asks for a code on a device you don't have with you, and offers only "Resend code" | The Mac's sign-in dialog shows only trusted devices | Sign in at appstoreconnect.apple.com in a browser instead: it lets you send the code to the trusted phone number |
| "Unable to Add for Review" lists missing items | Fields on other pages: age rating, content rights and category (App Information), copyright (version page), price, App Privacy | Fill each one and **Save** or **Publish** on that page; the list shrinks with each try |
| Screenshots: "File dimensions are invalid" | Wrong size for the slot | Read the sizes under the drop area; for the medium slot use 1206 × 2622 |

Clear the Mac's DNS cache:

```bash
sudo dscacheutil -flushcache; sudo killall -HUP mDNSResponder
```

## 13. Copy-paste checklist

```
WEEK 1: things that wait on other people
[ ] Name, domain and trademark checked; domain bought
[ ] Apple Developer Program active
[ ] Paid Apps agreement, bank and tax active
[ ] Small Business Program applied for
[ ] Decided what may be public (home address): free or paid Android, EU or not
[ ] Google Play account verified, physical Android phone verified
[ ] Providers chosen, template filled in for each new one
[ ] Cloud quotas checked and increases requested
[ ] Permission to email real users requested

BACKEND AND SITE
[ ] Privacy, terms, support and account deletion pages live on the domain
[ ] Prod secrets in the secret store
[ ] Prod deployed, alarms OK, alert email confirmed
[ ] Subscription product created and Ready to Submit
[ ] Subscription provider prod set up, test event returns 200

IOS BUILD
[ ] Bundle ID registered, app record created
[ ] Xcode signed in to the paid team
[ ] One iPhone registered
[ ] App Store Connect API key on this Mac
[ ] Icon and launch screen final
[ ] Consent shown before data goes to third parties or AI
[ ] Version 1.0.0, all committed, tests pass
[ ] Built and uploaded

SUBMIT
[ ] Tested on a real phone: sign-up, main feature, purchase, delete account
[ ] Screenshots, texts, URLs, privacy answers, age rating
[ ] Reviewer account created in prod, with paid features on
[ ] Build selected, subscription attached
[ ] Submitted for review

ANDROID
[ ] Upload key created and backed up
[ ] Target API level meets Google's current rule
[ ] Internal testing build uploaded
[ ] Closed test: 12 testers for 14 days
[ ] Production access granted, released
```
