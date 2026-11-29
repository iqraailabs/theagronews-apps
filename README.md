# The Agro News — app downloads

This repository holds **only the finished app files** for The Agro News. No source code
is published here.

| App | Who it is for | Android | iPhone |
|---|---|---|---|
| **The Agro News** (দ্য এগ্রো নিউজ) | readers of theagronews.com and agronewstoday.com | [Latest reader release](https://github.com/iqraailabs/theagronews-apps/releases?q=reader&expanded=true) | same release, `.ipa` file |
| **The Agro News Newsroom** (নিউজরুম) | newsroom staff only, needs an ERP login | [Latest newsroom release](https://github.com/iqraailabs/theagronews-apps/releases?q=newsroom&expanded=true) | same release, `.ipa` file |

## Installing on Android

1. Open the release and download the `.apk` file.
2. Open the downloaded file. If Android asks, allow your browser to install apps.
3. Tap **Install**.

### Automatic updates

Both apps update themselves from this repository:

* **Every 6 hours** the app checks [`updates.json`](updates.json) for a newer build, also
  when it is closed. On Android 12 and newer, with the app closed, the update installs on
  its own. Otherwise it downloads in the background and the app offers **Install** the
  next time you open it.
* **Manual check:** reader app → Profile tab → *App updates* → *Check for updates now*.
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

iOS does not let an app install its own updates. The app still checks every 6 hours and
on *Check for updates now*, and opens the new release for download.

## For maintainers

`updates.json` is the update manifest the apps read. To publish a build: create a release
tagged `reader-v<version>` or `newsroom-v<version>` with the `.apk` (and `.ipa`), then
update that app's entry in `updates.json` (versionCode, versionName, url, sha256, size).
The apps only pick up a build whose `versionCode` is higher than the installed one.
