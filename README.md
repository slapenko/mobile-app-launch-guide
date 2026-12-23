# Mobile app launch guide

A step-by-step checklist for taking a mobile app from "it runs on my machine" to
the App Store and Google Play.

**[Open the guide →](mobile-app-launch-guide.md)**

## Why this exists

Writing the app is only part of launching it. The rest is spread over many
consoles and help pages: developer accounts, tax forms, signing keys, privacy
answers, subscriptions, cloud quotas, email approval, screenshots, app review.
Many steps wait on someone else, and a few choices can't be undone.

This repo keeps all of those steps in one place, in an order that avoids
waiting. I wrote it while launching my own app so I wouldn't have to work it all
out again for the next one. It's public so that anyone planning a launch can use it.

## Who it's for

Solo developers and small teams releasing an app, especially a first one. It
assumes you can already build and run your app.

It covers iOS in the most detail, since that's the launch it came from. The
Android section is shorter. Build commands are for Flutter, but most steps apply
to any framework.

## What's inside

| File | What it covers |
|---|---|
| [mobile-app-launch-guide.md](mobile-app-launch-guide.md) | The main guide: every step, common problems, and a short checklist to copy |
| [providers/cloud-aws.md](providers/cloud-aws.md) | Backend steps for AWS |
| [providers/cloud-template.md](providers/cloud-template.md) | Blank version for another cloud |
| [providers/subscriptions-revenuecat.md](providers/subscriptions-revenuecat.md) | Subscription steps for RevenueCat |
| [providers/subscriptions-template.md](providers/subscriptions-template.md) | Blank version for another subscription service |

## How to use it

1. Read [section 0](mobile-app-launch-guide.md#0-start-these-first-they-take-days)
   today, even if the app isn't finished. Those steps can take days or weeks.
2. Make the [permanent decisions](mobile-app-launch-guide.md#1-decide-the-permanent-things)
   before the first upload.
3. Copy the files into your own private repo or notes, and tick the boxes there.
4. If you use another cloud or subscription service, fill in its template.
5. Skip what doesn't apply, such as subscriptions in an app that sells nothing.

Never put passwords, API keys or reviewer logins in your copy. Use a password
manager.

## Keep in mind

- Store rules, prices and menus change often. The guide was last checked in
  **December 2026**; where it disagrees with Apple's or Google's own pages, trust
  theirs.
- It describes one developer's experience, based in the US. It isn't legal or tax
  advice.
- This project isn't affiliated with Apple, Google or any provider it mentions.

## Contributing

Corrections and new provider guides are welcome as issues or pull requests. For a
store rule, please link the official page. Leave out secrets, account IDs and
personal details.

## License

[MIT](LICENSE). You can use, change and share the guide, including commercially, as
long as you keep the copyright and license notice.
