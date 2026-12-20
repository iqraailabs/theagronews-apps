# The Agro News — app downloads

This repository holds **only the finished app files** for The Agro News. No source code
is published here.

The reader app comes in two editions, each its own app: install the one for the
newspaper you read (or both).

| App | Who it is for | Android | iPhone |
|---|---|---|---|
| **The Agro News** (Bengali) | readers of [theagronews.com](https://theagronews.com) | [Latest Bengali release](https://github.com/iqraailabs/theagronews-apps/releases?q=bangla&expanded=true) | same release, `.ipa` file |
| **Agro News Today** (English) | readers of [agronewstoday.com](https://agronewstoday.com) | [Latest English release](https://github.com/iqraailabs/theagronews-apps/releases?q=english&expanded=true) | same release, `.ipa` file |
| **The Agro News Newsroom** (নিউজরুম) | newsroom staff only, needs an ERP login | [Latest newsroom release](https://github.com/iqraailabs/theagronews-apps/releases?q=newsroom&expanded=true) | same release, `.ipa` file |

## Installing on Android

1. Download the `.apk` file from [theagronews.com/apps](https://theagronews.com/apps) or
   [agronewstoday.com/apps](https://agronewstoday.com/apps), or from the release here.
2. Open the downloaded file. If Android asks, allow your browser to install apps.
3. Tap **Install**.

### Automatic updates

All three apps update themselves from this repository:

* **Screens (reader apps, from 1.1.2):** new screens are fetched in the background, checked against
  a signature, and appear the next time the app is opened. Nothing to tap, on any Android version.
* **Whole app:** every 6 hours the app checks
  [`updates.json`](updates.json) for a newer build, also when it is closed. On Android 12 and newer, with the app closed and the permission below given once, the update installs on
  its own. Otherwise it downloads in the background and the app offers **Install** the
  next time you open it.
* **Manual check:** reader apps → Profile tab → *App updates* / *অ্যাপ আপডেট* →
  *Check for updates now* / *এখনই আপডেট খুঁজুন*.
  Newsroom app → Profile → *অ্যাপ আপডেট* (also on the sign-in screen: *অ্যাপ আপডেট খুঁজুন*).
  The same card has the switch that turns automatic updates off.
* The first update asks once for permission to install apps ("Allow from this source").
* Every download is checked against the SHA-256 in `updates.json`, and Android only
  accepts an update signed with the same key as the installed app.

## Installing on iPhone

Apple only allows App Store installs without a developer certificate, so the iPhone file
here is **unsigned**. Install it with a free side-loading tool that signs it with your own
Apple ID: [AltStore](https://altstore.io), [SideStore](https://sidestore.io) or
[Sideloadly](https://sideloadly.io). With a free Apple ID the app must be refreshed every
7 days (AltStore / SideStore do this automatically).

iOS does not let an app install its own updates. The app still checks every 12 hours (6 for the newsroom) and
on *Check for updates now*, and opens the new release for download.

## For maintainers

`updates.json` is the update manifest the apps read. To publish a build: create a release
tagged `bangla-v<version>`, `english-v<version>` or `newsroom-v<version>` (Bengali reader
releases up to 1.0.4 are tagged `reader-v<version>`) with the `.apk` (and `.ipa`), then
update that app's entry in `updates.json` (versionCode, versionName, url, sha256, size).
The apps only pick up a build whose `versionCode` is higher than the installed one.
