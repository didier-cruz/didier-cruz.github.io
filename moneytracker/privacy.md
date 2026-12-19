---
title: Privacy Policy — MoneyTracker
lang: en
---

# Privacy Policy — MoneyTracker

**Controller:** Didier Cruz
**Application:** MoneyTracker (`com.melo.moneytracker`)
**Last updated:** 18 December 2026 (app version 1.19)

---

## Summary

**Your financial data is stored on your phone.** Everything you record —
accounts, movements, categories, goals, budgets, installment purchases, loans and
receipt photos — is stored in **your device's private storage**. MoneyTracker has
no server: the app has no user accounts and requires no sign-up. It only leaves
your phone if **you** choose to make a backup: to a file you keep wherever you
like or, optionally, to your own Google Drive, encrypted with your password (see
"Backup to Google Drive").

**Since version 1.7, the app shows Google AdMob ads** at the bottom of the Balance
screen (in earlier versions, also on Analysis). To do so it uses the internet, and Google's ads SDK collects some
technical device data (not your finances), as explained below. People who were
already using the app with recorded movements before version 1.7 see no ads, and
for them the app does not contact Google.

**Since version 1.9 you can scan a receipt or dictate a movement.** Both features
are optional and process the image and your voice **on your phone**: the receipt
photo, the audio and the recognised text are not sent to anyone. To work, scanning
uses Google Play services components that send Google technical usage metrics, and
dictation downloads a speech-recognition model once from Hugging Face. Details
below.

**Since version 1.11 you can turn on automatic capture.** It is optional: if
you give MoneyTracker notification access, it reads **only** Google Wallet
purchase alerts and your bank's alerts by text message or Gmail, and puts them
in "To review" so you don't have to type them. Everything happens **on your phone**;
nothing it reads is sent to anyone. Details below.

## What data we collect

**Financial data: none.** Your amounts, accounts, categories, descriptions and
photos are not sent to anyone, including the ad network. The app does not pass
keywords or screen content to Google to choose ads.

**Data collected by Google's ads SDK** (Google Mobile Ads), automatically, to show
ads, measure them (analytics) and prevent fraud:

| Data | Why |
|---|---|
| IP address, from which the device's **approximate location** can be inferred (city or region, never the precise location) | Choose ads for your area and comply with each country's laws |
| Android **advertising ID** and app set ID | Show relevant ads, cap how often you see the same one and detect fraud |
| **Interactions with ads** (whether they were shown or tapped) and with the app (for example, that it was opened) | Measure ads and pay the developer |
| **Diagnostics** about app and SDK performance | Keep ads working well without wasting battery |

Google receives this data encrypted in transit (TLS) and handles it under its own
policy: [How Google uses information from sites or apps that use our
services](https://policies.google.com/technologies/partner-sites). MoneyTracker's
developer **does not receive this data**: AdMob only shows anonymous totals, such
as how many ads were shown and how much they earned.

**Technical data from receipt scanning (Google ML Kit).** When you scan a receipt,
the camera, document cropping and text reading are handled by Google Play services
components (ML Kit) **on your phone**. The photo and the text read from it **are
not sent to Google or anyone else**. ML Kit does send Google performance and usage
metrics for those features: response times, the app's package name and version,
error codes and the configuration used. They are encrypted in transit, Google uses
them to measure, debug and improve ML Kit, and does not share them with third
parties ([ML Kit data disclosure](https://developers.google.com/ml-kit/android-data-disclosure)).

**Dictation model download (Hugging Face).** The first time you use "Dictate", the
app tells you the size (about 57 MB) and, if you agree, downloads the Whisper
speech-recognition model from **huggingface.co**. As with any download, Hugging
Face sees your IP address and technical request data, under its
[privacy policy](https://huggingface.co/privacy). The download carries none of
your data, and afterwards dictation works offline.

**Permissions the app declares:**

- **Internet and network state:** for ads only. Offline, the app works the same
  and shows no ads.
- **Advertising ID** (and Android's Privacy Sandbox ad permissions): for ads, as
  explained above.
- **Notifications:** for the payment reminders you turn on. Asked only when it
  makes sense, and you can refuse it; the app works the same.
- **Phone-startup notice:** so those reminders stay scheduled after a reboot.
  Reminders are **local**: created and shown on your phone, without internet.
- **Microphone:** for "Dictate" only. It is requested the first time you tap
  "Dictate", after explaining why, and you can refuse it; the app works the same.
  The audio is kept for a few seconds in a private temporary file, turned into
  text on your phone and **deleted** when done. It is never stored permanently or
  sent anywhere.

The app **does not ask for precise location, contacts, camera or external
storage**. Receipt scanning does not need the camera permission: Google Play
services' document scanner opens the camera and the app only receives the scanned
image. You can check the permissions under "App permissions" on Google Play.

## Your choices about ads

- **If you live in the European Economic Area, the UK or Switzerland**, the first
  time you open the app you will see Google's consent form. You can accept or
  refuse personalised ads. If you refuse, you will still see ads, but not
  personalised ones. You can change your decision at any time from the side
  menu, under **"Ad privacy"**.
- **In any country** you can reset or delete your advertising ID in Android
  settings (*Settings → Privacy → Ads* or *Google → Ads*, depending on the phone).
  Without an advertising ID, ads are not personalised.
- **We block sensitive categories** in AdMob: dating, "get rich quick" and casino
  games. We also review gambling and cryptocurrency ads and block them when they
  appear.

When you attach a receipt photo, the app does not use the camera directly: it
asks Android to open **your camera app** or **the system photo picker**, and
receives only the photo you take or choose. When you scan a receipt, the app only receives the scanned image; it is kept as the
movement's receipt if you save the movement. The backup works the same way: the
file is saved or opened through **Android's file picker**, in the location you
choose. At no point can the app see your other photos or files.

## What the app stores, and where

The data you enter is held in these places, **all private to the app and on your
own device**:

| What | Where | Contents |
|---|---|---|
| Your finances | Local database `moneytracker.db` | Accounts, starting balances, movements, categories, goals, budgets, installment purchases, loans (rate, installments, insurance and fees), the date of your last backup, your reminder settings (time and reminder types, including the backup reminder) and whether you completed the welcome |
| Scheduled reminders | The app's private storage | The date and text of upcoming reminders, so they can be re-armed if you restart your phone |
| Receipt photos | The app's private folder | Photos you attach to your movements (up to 6 per movement), including scanned receipts |
| Dictation model | The app's private folder | The speech-recognition model (about 57 MB), only if you used "Dictate". It holds none of your data; it is deleted when you clear the app's data or uninstall it |
| Temporary files | The app's private cache | A dictation recording (deleted once turned into text) and a scan's working copy (deleted on the next scan once older than 24 hours, when you clear the app's data, or when Android clears the cache) |
| Automatic capture | Local database and the app's private storage | Alerts waiting in "To review" (amount, merchant, card, last 4 digits and time), which account goes with each card and, briefly, the alert text until the app interprets it. Only if you turned capture on |
| Capture settings | Local app storage | The latest copy of the public settings file |
| Your language choice | Local app storage | Only whether you picked Spanish or English |
| Your choice about personalised ads | Local app storage (kept by Google's SDK) | Only if you were shown the consent form (Europe, UK, Switzerland) |

That storage is private: Android prevents other apps from reading it. No one else
can access it, and neither can we — we have no technical means to do so, because
we have no server and the information is not sent to us.

The app also has Android's automatic backup disabled (`allowBackup="false"`), so
your financial data is not copied to Google's servers either.

## Automatic capture from notifications

Since version 1.11, in *Settings → Automatic capture* you can let MoneyTracker
read your purchase alerts. It is **optional** and stays off until you turn it on.

- **El Salvador only.** Capture only recognizes alerts from Salvadoran banks, so
  it is only offered on phones in El Salvador. To tell, the app checks on the
  phone itself the country of the SIM and of the mobile network (no permission
  needed), or the time zone if there is no SIM. That value is not stored or sent
  to anyone. Outside El Salvador the option does not appear and, if it was on,
  it is turned off.
- **Which permission it uses.** Android's notification access. When you turn it
  on, Android warns that the app will be able to read "all your notifications":
  that is the system's general permission, but MoneyTracker **only does what this
  section says**. You can remove it at any time from the same screen or from
  Android's settings.
- **What it reads.** Only **Google Wallet** purchase notifications; from the
  **Google Messages** app, only text messages whose sender is a bank on a closed
  list (today, Banco Agrícola and Banco Cuscatlán); and from **Gmail**, only the
  notification of emails whose sender is a bank on that list (today, Banco
  Promerica). For an email, the notification carries the subject and the start
  of the message; the app does not open your mailbox or read the full email.
- **What it doesn't read.** Every other notification is discarded **without
  opening it**: chats, social media and any other app. In Messages and Gmail, the
  app first checks who sent it; if it is not one of those banks, it **does not
  read the message or the email**. Your personal texts and emails are never
  read, stored or counted.
- **What it keeps.** From each recognized alert: amount, merchant, card name,
  last 4 digits (when the alert includes them) and time. The original text is kept briefly in the app's private
  storage until the app interprets it, and then deleted. If you save a purchase,
  the app remembers which account goes with that card (by its last 4 digits);
  you can make it forget from the same screen.
- **Nothing is saved as a transaction on its own.** What it reads waits in "To
  review": you check it and decide what to save or discard. Anything you don't
  confirm is deleted after 90 days.
- **Nothing leaves your phone.** Reading and interpreting happen on the device.
  No alert, amount or merchant is sent to the developer, to Google or to anyone
  else.

**Remote capture settings.** So that capture can be paused if it fails with a
bank or a phone model, every few hours the app downloads a public settings file
from `didier-cruz.github.io` (GitHub Pages). The download carries none of your
data: no identifiers, amounts or anything from your notifications. As with any
internet connection, GitHub receives the phone's IP address and handles it under
its [privacy
statement](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement).
It only happens in versions that include capture.

## Backing up your data

Since version 1.2 you can create a **backup file** containing all your data and
receipt photos. It works like this:

- **It is only created when you ask for it**, from the Backup screen. The app
  never backs up automatically or sends a backup anywhere on its own.
- **You decide where it goes.** You can save it to a folder on your phone or
  share it with an app of your choice (for example, your email or a cloud storage
  service). From then on the file is subject to the terms and privacy policy of
  **that** app or service, not MoneyTracker's. We never receive a copy.
- **Optional password.** If you turn on "Protect with a password", the file is
  encrypted with AES-256 and cannot be opened without it. The password is not
  stored anywhere: if you forget it, **no one can recover that backup**, us
  included. Without a password, anyone who obtains the file can read its
  contents, so keep it somewhere you trust.
- **Restoring** replaces the app's data with the data in the file you pick. The
  file is read on your phone; nothing is sent to any server.

### Backup to Google Drive

In versions that include it, you can keep your backup in **your own Google
Drive** instead of saving or sharing it by hand. It is **optional** and works
like this:

- **You connect it.** The first time, Google shows its permission screen and
  you pick the account. MoneyTracker asks for **a single permission**: to see,
  create and delete **its own files** in a hidden folder of your Drive (the
  "application data folder"). **It cannot see, open or change any other file**
  in your Drive, and you do not see that folder in the Drive app.
- **What it uploads.** Only the backup file, **always encrypted with your
  password** (a password is required for Drive), plus this technical data to
  list it: date, app version and phone model. Google stores the encrypted file;
  without your password neither Google nor we can read it.
- **How many copies.** The 2 newest are kept; when a new one is uploaded, the
  app deletes the older ones from that folder. They use **your** Google account
  storage.
- **Restoring** downloads the backup to your phone, decrypts it there with your
  password and replaces the app's data.
- **We receive nothing.** The file goes straight from your phone to your Google
  Drive. There is no MoneyTracker server in between, and Drive access is used
  **only** to save, list, download and delete your backups.
- **Disconnecting.** On the Backup screen, "Disconnect Google Drive" revokes
  the permission. You can also remove it at
  [myaccount.google.com/permissions](https://myaccount.google.com/permissions).
  Backups already in Drive are not deleted when you disconnect or uninstall the
  app; you can delete them from the Google Drive settings (*Manage apps →
  MoneyTracker → Delete hidden app data*).

MoneyTracker's use and transfer to any other app of information received from
Google APIs will adhere to the [Google API Services User Data
Policy](https://developers.google.com/terms/api-services-user-data-policy),
including the Limited Use requirements.

## Who we share your data with

**Your financial data: no one.** It only leaves the app if you choose to: by
sharing a backup file or uploading it, encrypted, to your Google Drive, as
described above, or by attaching a screenshot that
shows it to a problem report.

**The technical data in the section above is received by Google** (Google LLC) as
the ad provider, and may be processed on servers outside your country. Google may
share it with the advertisers and ad networks it works with, under its policy
and, in Europe, according to what you accept in the consent form.

**ML Kit's technical metrics** reach Google only if you use receipt scanning, and
**the dictation model download** is served by Hugging Face only if you use
"Dictate", as explained above. Neither carries your financial data, your photos
or your voice.

**Problem reports and "Contact us" messages** reach the developer through
Google Forms, only if you send one (see the next sections).

Beyond that, MoneyTracker includes no other analytics, automatic crash
reporting or social media services.

## Reporting a problem

In *Settings → About → Report a problem* you can tell us about a bug. It is
optional and works like this:

- **The app only opens a Google Forms form in your browser.** It sends nothing
  on its own: you write the report and decide whether to send it.
- **The app pre-fills five technical details** to help us reproduce the bug:
  the app version, the phone model, the Android version, the theme (light or
  dark) and the language. You see them in the form before sending and can
  change or delete them. **It never includes your financial data.**
- **The form asks you to sign in with your Google account**, because it lets you
  attach screenshots or videos as evidence. When you upload a file, Google
  records your Google account's name and photo, and the developer can see them
  next to the file.
- **Attachments are optional and are stored in the developer's Google Drive.**
  A screenshot of the app may show amounts, accounts or transactions: if you
  don't want to share them, cover them before uploading. Anything you attach is
  used only to resolve your report.
- **Your email is optional:** leave it only if you want us to reply.

We receive only what you send in the form. We use it to find and fix the
problem and delete it once it is no longer needed; if you want it deleted
sooner, write to us through "Contact us". Google processes the form under its
[privacy policy](https://policies.google.com/privacy).

## Contact us

In *Settings → About → Contact us* (or through the
[contact form](https://didier-cruz.github.io/moneytracker/contact.html)) you can send us questions, suggestions or requests about
your data. It is optional and works like this:

- **The app only opens a Google Forms form in your browser.** It sends nothing
  on its own: you write the message and decide whether to send it.
- **No sign-in is needed** and no Google account is required, and the form does
  not accept file uploads.
- **We receive the reason and your message**, plus the app version and the
  language, which the app pre-fills so we can understand your case. **It never
  includes your financial data**; please don't write balances, account numbers
  or passwords in the message: we don't need them.
- **Your email and your name are optional:** leave them only if you want us to
  reply.

We use your message only to reply or to handle what you ask, and delete it once
it is no longer needed; you can ask us to delete it sooner through the same
form. Google processes the form under its
[privacy policy](https://policies.google.com/privacy).

## How long your data is kept, and how to erase it

Your data stays on your device for as long as you want it there. Since we hold no
remote copy, you have complete control over it:

- **Delete a single item:** remove it from within the app.
- **Delete everything at once:** Android Settings → Apps → MoneyTracker →
  Storage → *Clear data*.
- **Uninstall the app:** Android automatically erases all associated data.

Any of the three is final and irreversible. **We keep no copy**, so there is
nothing to request from us.

The technical data Google receives for ads is kept and deleted by Google under its
policy. You can reset or delete your advertising ID in Android settings, and
manage your data with Google at [myaccount.google.com](https://myaccount.google.com).

**Backup files** you have created are not part of the app: they live wherever you
saved or sent them, and uninstalling the app **does not delete them**. To remove
them, delete them from that folder or service.

## An important warning about your data

Precisely because nothing is sent to the cloud on its own, **if you lose your
device, factory-reset it or uninstall the app, you can only recover your
information if you previously created a backup file and kept it off the phone**.
The app shows the date of your last backup so you know how recent it is.

## Children

MoneyTracker is not directed at children under 13. We do not knowingly collect
children's data, and the ads are not meant for them.

## Your rights

Regulations such as the EU's GDPR and California's CCPA grant you rights of
access, rectification, erasure and portability over your personal data. In
MoneyTracker those rights are satisfied by design for your financial data: **you
already hold all of it, on your device, and only you can view, change or delete
it.**

If you sent us a problem report or a message, you can ask us what we received
or to delete it, along with its attachments, through "Contact us".

For ad data, Google is responsible: you can exercise your rights with Google,
withdraw or change your consent from "Ad privacy" (in Europe) and reset your
advertising ID in Android settings. If in doubt, write to us and we will point
you in the right direction.

## Changes to this policy

Should a future version of the app change this behaviour — by adding an automatic
cloud backup or a new ad network, for example — this policy will be updated **before** that version
is published, and the change will be stated prominently in the update description
on Google Play.

**History:** 6 November 2026 — added receipt photos (version 1.1), installment
purchases and the backup file with optional password (version 1.2). 13 November
2026 — added loans and local payment reminders, with the notifications and
phone-startup permissions (version 1.6). 18 November 2026 — the app shows Google
AdMob ads and, for them only, uses the internet and the advertising ID; your
financial data still never leaves the phone (version 1.7). 22 November 2026 —
added receipt scanning and voice dictation, processed on the phone, with the
microphone permission, Google ML Kit's technical metrics and the dictation model
download from Hugging Face; and the local backup reminder (version 1.9). 23 November 2026 — added
"Report a problem": it opens a Google Forms form pre-filled with technical
details, which asks you to sign in with Google and lets you attach screenshots
or videos (version 1.10). 29 November 2026 — adds optional automatic capture
from notifications, using Android's notification access, which only reads Google
Wallet alerts and bank alerts by text message or Gmail and processes them on the
phone; and the
download of its public settings file from GitHub Pages (version 1.11). 2 December 2026 — the ad now shows on
Balance only: the Analysis screen is retired and its charts move to other
screens; the data collected does not change. 2 December 2026 — adds the optional
backup to your own Google Drive, always encrypted with your password and kept in
the app's private folder, with the Google API Limited Use statement (version 1.14).
2 December 2026 — automatic capture is limited to El Salvador, based on the SIM
or network country, checked only on the phone (version 1.15). 18 December
2026 — adds "Contact us", a Google Forms form with no sign-in, which replaces the
contact email (version 1.19).

## Contact

For any question about this policy, write to us from *Settings → About →
Contact us* in the app or through the **[contact form](https://didier-cruz.github.io/moneytracker/contact.html)**, no sign-in
needed.

---

*This policy describes the actual behaviour of the published version of
MoneyTracker. The permissions the app declares can be reviewed on Google Play.*
