# Xgo Wi-Fi Security Checker — v1000.0

An original defensive Wi-Fi security guide, checklist, quiz and
report tool by Xgo. Dark terminal style with a red accent (changeable
in Settings), inspired only by the general layout of a terminal
screenshot Joel shared — **no outside branding, name, logo, text or
code is copied**. The name, colours, layout and copy are original.

Open `index.html` in a browser. Single file, no accounts, no keys, no
network calls. Phone-first (375px), left-hand vertical scroll navigation,
every button works.

## What's new in v1000.0

Version numbers are labels — v1000.0 groups these real improvements:

- **Security score dashboard** — overall score combining the router
  checklist (60%), last password test score (25%) and fake-spotting
  quiz best score (15%), with stat cards.
- **Fake-spotting quiz** — 6 scenarios with instant feedback.
- **More warning signs** — certificate warnings, pages asking for
  more than they should, trailing-space network names.
- **Router setup steps** — generic step lists for provider routers
  and TP-Link / Netgear / ASUS style menus, with a follow-your-manual
  warning.
- **WPA3 transition guide** — mixed mode, older gadgets, guest
  network for stragglers.
- **Device inventory checklist** — add/remove your own devices,
  saved on-device, with a monthly tidy-up list.
- **Score history** — save dated snapshots of your score.
- **Printable / exportable report** — refresh, copy, download as
  `.txt`, or print.
- **Weekly / monthly demo summary** — from your saved snapshots
  only, clearly labelled demo.
- **Settings** — theme accent (red/cyan/green/amber) and font size,
  saved on-device.
- **Expanded help** — including Scamwatch / cyber.gov.au pointers
  (typed yourself, never via suspicious links).

## What it does

- **Spot a fake / evil-twin network** — duplicate SSID, sudden
  disconnect followed by a password prompt, an open same-name copy,
  wrong login page, too-good-to-be-true names, sudden signal jumps.
- **Demo network list** — clearly labelled demo data, including a
  same-name open copy to learn from.
- **Own-router checklist with score** — WPA2/WPA3, strong unique
  password, WPS off, firmware up to date, admin password changed,
  guest network, remote management off. Ticks saved in local storage
  on the device only, with a % score and progress bar.
- **Password strength checker** — runs locally in the page; nothing
  typed is sent, saved or logged. Only the 0–5 score is kept for
  the dashboard.
- **What to do if you connected to a fake network** — disconnect and
  forget it, change passwords, enable two-factor authentication,
  check accounts, tell the venue, call your bank if money is involved.

## Honest limits

- **Demo only.** The network list and summaries are invented or based
  on your own saved ticks. This app does **not** scan real Wi-Fi
  networks and has no real network access or monitoring.
- **Defensive only.** No hacking, no password capture, no
  deauthentication, no fake login pages, nothing offensive.
- Router steps are generic guidance — menus differ by brand and
  firmware. Follow your router manual or provider.
- General guidance only — for serious concerns, contact your internet
  provider or a qualified technician.

## Price

Suggested: **A$20/month**.

© 2026 Joel Garland / Xgo — All rights reserved. Do not copy,
redistribute or use commercially without permission.

## New specifications v1000.0

Upgraded locally to the Xgo new specifications (28 Dec 2026): v1000.0
label visible in-app, left-hand scrolling icon rail with every button
working (active page marked for assistive tech), phone-first layout
with everything in line and no horizontal overflow at 390px, dark
terminal design, honest demo limits in-app and below, and
local/offline-first privacy — no network calls, your data stays on
this device.

### How to use

1. Open `index.html` in any browser (phone-first; use the left-hand scrolling icon rail to move between pages).
2. Home: read your security score, then work through Spot fake, Router and Password in order.
3. Tick off the router checklist, test a password locally, and try the fake-spotting quiz.
4. Open Report to copy or print your summary; Settings changes accent colour and text size.

### Honest limits

Demo only — no real scanning, capturing, connecting or network access. Network names and summaries are invented demo data or based on your own saved ticks. Password scoring happens locally; never type a real password into any site you do not trust — here it is never sent or stored, but the habit matters.

### Guide and promo

In the GitHub package, see the step-by-step guide picture
`guide.png` and the short promo video `promo.mp4` — they show what
this package does before you open it.

### Permission rules and licence

Ask first: open an issue and get permission before coding on this
project. Pull request only — no direct pushes — with at least one
approval, and moelzy merges. All Rights Reserved © 2026 Joel
Garland / Xgo — do not copy, redistribute or use commercially
without permission (see `LICENSE`).

## 👑 Subscribe — A$20/month (Stripe or PayPal, subscription only)

- **Subscribe with Stripe — A$20/month:** live now — [subscribe safely on Stripe](https://buy.stripe.com/7sY14nbvdgUp8IebJM33W00) (pay only on Stripe checkout).
- **Subscribe with PayPal — A$20/month:** checkout being set up by the owner (not live yet, no payment taken here).
- Subscription only — no one-off purchase. Software package + app included; cancel any time with Stripe (or PayPal once live).
- Pay only on Stripe or PayPal checkout — never by bank transfer, gift card or code. No card details are entered in this app.
- PayPal subscription checkout is still being set up by the owner; the Stripe link above is the live checkout. Owner bank/tax setup stays inside Stripe/PayPal only — never in chat or this repo.


## Testing

With Node.js installed, run `node test.js` from this package folder. All checks should pass before any change is merged. Changes are ask-first and pull-request only, and only moelzy merges.

## Add to your phone Home Screen

Open this package's `index.html` in your phone browser, then use **Add to Home Screen** (iPhone Safari: Share button; Android Chrome: browser menu) to keep an Xgo shortcut with the rest of your apps. This is a browser shortcut, not an App Store or Google Play install: it opens the same page, needs the file or hosted page to stay where it is, and does not change the honest demo/starter limits above. It never asks for your password, card details or one-time codes.


## Files (17 top-level entries)

`.editorconfig` · `.gitattributes` · `.github` · `.gitignore` · `404.html` · `BRANCH-PROTECTION.md` · `CHANGELOG.md` · `CODE_OF_CONDUCT.md` · `CODEOWNERS` · `CONTRIBUTING.md` · `index.html` · `LICENSE` · `PRIVACY.md` · `README.md` · `SECURITY.md` · `SUPPORT.md` · `test.js`

The app/demo files are the starting point; the support, privacy, security, licence, changelog and GitHub permission files explain the honest demo/starter limits and how to get help. Ask first / pull request only / only moelzy merges; never send passwords, card details or one-time codes. Where a subscription is shown, pay only through the official Stripe checkout link in this README (PayPal only once the owner confirms it is live).

## Support

See `SUPPORT.md` for how to get help, the honest demo/starter limits, and the permission-only contribution rules (ask first, pull request only, only moelzy merges).

See `PRIVACY.md` for what stays on your device, the external checkout/link rules, and the honest demo/starter limits (ask first, pull request only, only moelzy merges).


## Package picture

Xgo WiFi Security Checker uses the Xgo realistic professional v4 picture (deep navy/gold, adult presentation, no cartoon/kid look), embedded as the hero/guide picture in `index.html`. Image: AI-generated realistic picture — not a photograph. Honest limits: Weekly / monthly demo summary — from your saved snapshots only, clearly labelled demo.
