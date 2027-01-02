<div align="center">

<img src="assets/icon.png" width="140" alt="Astvion Store — origami star app icon">

# Astvion Store

### Open-source Android apps, straight from the people who made them.

A free, open-source **alternative app store for Android** with **2,237 verified
open-source apps** in 15 categories. Every APK downloads **directly from the
developer's own GitHub, GitLab or Codeberg release** — no account, no ads,
no repacking, no middleman.

[![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-blue.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/platform-Android%207.0%2B-3ddc84.svg)](#download)
[![Catalog](https://img.shields.io/badge/catalog-2,237%20apps-f59e0b.svg)](https://github.com/saha-likhon/Astvion-Data)
[![Kotlin](https://img.shields.io/badge/Kotlin-Jetpack%20Compose-7f52ff.svg)](#build-from-source)
[![Account](https://img.shields.io/badge/account-not%20required-brightgreen.svg)](#faq)
[![Website](https://img.shields.io/badge/website-astvionstore.vercel.app-black.svg)](https://astvionstore.vercel.app)

[Download](#download) ·
[Features](#features) ·
[Screenshots](#screenshots) ·
[How it works](#how-it-works) ·
[Submit your app](#for-developers-submit-your-app) ·
[FAQ](#faq) ·
[Website](https://astvionstore.vercel.app)

</div>

---

## Why Astvion?

Big app stores stand between you and the developer. They repackage APKs,
demand an account, show ads, and decide what you are allowed to install.

Astvion flips that around:

- **The developer's release is the store shelf.** You get the exact APK the
  developer published, byte for byte.
- **No account, ever.** Browse, download and install without signing in.
- **The catalog lives in the open.** All 2,237 listings sit in a public JSON
  file in [Astvion-Data](https://github.com/saha-likhon/Astvion-Data), so
  anyone can inspect, suggest or submit.
- **New apps need no app update.** Approved submissions flow into the store
  through the remote catalog automatically, and the catalog syncs every
  6 hours with newly verified open-source apps.

Inside you will find music players, privacy tools, browsers, keyboards,
video downloaders, games, readers and more — including
[Nokshi Keyboard](https://github.com/saha-likhon/Nokshi-Keyboard), Nabbo.

## Screenshots

<div align="center">
<img src="assets/screens.png" width="760" alt="Astvion Store — Home, app detail, categories, My Apps and Settings in the Pastel Glass design">
</div>

## Features

| | Feature | What it does |
|---|---|---|
| ⬇️ | **Direct downloads** | APKs come from the developer's own release page, checked by size and SHA-256 digest when one is published |
| 🗂️ | **2,237 apps, 15 categories** | Tools, Privacy, Music, Media, Social, Productivity, Customization, Games, Browsers, Reading, Health and more |
| ☁️ | **Remote catalog** | Approved apps appear in your store on the next refresh — no Astvion update needed |
| 🛰️ | **Orbit following** | Follow an app's releases and get an update badge in My Apps when a new version lands |
| 🛡️ | **Security check** | APK SHA-256, signing certificate and full permission list for every app, before and after install |
| ✦ | **AI search** | Type what you need — "private chat app", "video download" — and matching apps are ranked on-device, no cloud key |
| 🎨 | **Pastel Glass design** | Cream canvas, pastel cards, floating glass dock, Space Grotesk type, Light / Dusk / Dark / OLED themes with pastel palettes |
| 🏆 | **XP, badges, wishlist** | Earn XP for installs and follows, keep a wishlist, and track downloads and updates in My Apps |
| 🔧 | **Installer options** | System installer, real Shizuku and Wireless ADB silent install, split-APK (XAPK/APKS/APKM) support, and installing APK files already on your phone |
| 🔍 | **Guardian & Sentinel** | Review permissions of installed catalog apps and scan certificates and sensitive permissions |
| 💾 | **Backup & restore** | Export XP, follows, wishlist and settings as JSON; restore them on any phone |
| 🚫 | **No account, no ads, no tracking** | Everything works signed-out; the optional profile never leaves your device |

### New in v0.1.3

1. **Wireless ADB silent install** — pair once (Android 11+) and install without the system dialog.
2. **Shizuku silent install** — silent installs through Shizuku when it is running.
3. **Background auto-update checks** — Astvion checks for updates in the background and notifies you.
4. **Orbit GitLab / Codeberg sources** — follow apps hosted on GitLab and Codeberg, not only GitHub.
5. **Guardian** — scan installed apps for risky permissions.
6. **Sentinel** — check installed APK hashes against a known-bad list.
7. **Sweep / Janitor cache cleaner** — clear Astvion's cache and leftover APKs, manually or daily.
8. **VirusTotal scan** — optional scan-before-install with your own VirusTotal API key.
9. **AI chat** — ask for app ideas with your own API key (OpenAI-compatible or Gemini).
10. **Leaderboard, badges and quests** — XP, levels and 17 badges earned from real use.
11. **Wrapped** — a monthly recap of what you installed and explored.
12. **Double dock** — two swipeable docks you can arrange yourself.
13. **Event sounds** — small sounds for installs and other events.
14. **Bundles** — create and share collections of apps.
15. **Split APK install** — install XAPK, APKS and APKM bundles in one session.
16. **Version channels** — Stable, Beta and Alpha channels in version history.
17. **Guide page** — built-in help for every feature.
18. **Cloud backup** — back up and restore your Astvion data to a file you control.

## How it works

```text
  Developer publishes a release        Astvion-Data (public catalog)
  on GitHub / GitLab / Codeberg  ──►   apps.json  +  config.json
                                                │
                                                ▼
  You tap Install in Astvion  ──►  APK downloads straight from the
                                   developer's release, is verified,
                                   then installed by Android
```

1. **Catalog** — Astvion reads the public catalog from
   [Astvion-Data](https://github.com/saha-likhon/Astvion-Data) and caches it,
   so browsing works offline too.
2. **Download** — the APK is fetched from the developer's own release assets,
   never from an Astvion server. Astvion hosts no APKs.
3. **Verify** — download size and SHA-256 digest are checked when the
   developer publishes them; the package name is read from the APK itself.
4. **Install** — Android's own installer (or Shizuku / Wireless ADB silent install, if you enable it)
   installs the app. Updates are flagged by Orbit when developers ship them.

## Download

**[⬇️ Download Astvion v0.1.3 APK](https://github.com/saha-likhon/Astvion-Store/releases/download/v0.1.3/Astvion-Store-v0.1.3.apk)** · [Website](https://astvionstore.vercel.app)


| | |
|---|---|
| **Latest release** | [GitHub Releases](https://github.com/saha-likhon/Astvion-Store/releases) |
| **Website** | [astvionstore.vercel.app](https://astvionstore.vercel.app) |
| **Requires** | Android 7.0 (API 24) or newer, phone |
| **Price** | Free — no ads, no paid tier |
| **SHA-256** | `4aa11d784c6de74b41b76fa01bad5505b0113abc259009b28fb986724488d844` |

Download the APK, open it, and allow "Install unknown apps" for your browser
or file manager once if Android asks.

> **Coming from a test build?** Release builds use a different signing key
> than the test builds, so uninstall the test version first, then install
> the release.

## For developers: submit your app

Listing your open-source app on Astvion is free and takes about a minute:

1. Open Astvion Store → **Submit app** (or open an issue directly in
   [Astvion-Data](https://github.com/saha-likhon/Astvion-Data/issues/new)).
2. Paste your GitHub / GitLab / Codeberg repository URL — name, category,
   description, icon and package name are prefilled for you to review.
3. Submit the prefilled GitHub issue.
4. After a human review, your app joins the remote catalog and appears in
   every user's store — **no app update required on their side**.

Your APKs are never rehosted or repackaged: users download from your own
releases, so you keep full control of distribution, signing and updates.
Add this badge to your README once listed:

```markdown
[![Get it on Astvion Store](https://img.shields.io/badge/Get%20it%20on-Astvion%20Store-f59e0b.svg)](https://astvionstore.vercel.app)
```

## FAQ

<details>
<summary><b>Is Astvion Store free?</b></summary>

Yes. Astvion is free and open source under GPL-3.0, with no ads and no
paid tier.
</details>

<details>
<summary><b>Do I need an account?</b></summary>

No. Browsing, searching, downloading and installing all work without any
login. The optional profile is stored only on your device.
</details>

<details>
<summary><b>Where do the APKs come from?</b></summary>

Directly from each developer's GitHub, GitLab or Codeberg release.
Astvion never repackages, modifies or rehosts apps.
</details>

<details>
<summary><b>How are apps reviewed?</b></summary>

Every submission is checked by a human before it enters the catalog: the
repository must be real, publish an installable APK, and match its listing.
</details>

<details>
<summary><b>How do updates work?</b></summary>

Follow apps with Orbit and Astvion flags new releases in My Apps. The
catalog itself updates remotely, so newly approved apps appear without
updating Astvion.
</details>

<details>
<summary><b>Which Android versions are supported?</b></summary>

Android 7.0 (API 24) and above, on phones.
</details>

## Build from source

Kotlin + Jetpack Compose (Material 3), minSdk 24, targetSdk 35.

```bash
git clone https://github.com/saha-likhon/Astvion-Store.git
cd Astvion-Store
./gradlew assembleDebug
```

## Credits

- **Design** — Pastel Glass, with the origami-star icon
- **Type** — [Space Grotesk](https://fonts.google.com/specimen/Space+Grotesk)
  (SIL Open Font Licence), plus Inter, Poppins, Manrope and friends in-app
- **Catalog apps** — every listed app belongs to its own developers; thank
  you for building in the open

## Licence

GPL-3.0 — see [LICENSE](LICENSE). App names and icons in the catalog are
the property of their respective developers.

---

<div align="center">

**Astvion Store** — open-source Android apps, straight from developers.

Made by [Rakesh Saha Likhon](https://github.com/saha-likhon) in Sherpur, Bangladesh ·
[Website](https://astvionstore.vercel.app) ·
[Catalog data](https://github.com/saha-likhon/Astvion-Data)

<sub>Keywords: android app store, open source app store, alternative app store,
F-Droid alternative, Play Store alternative, GitHub releases, APK downloader,
free android apps, privacy apps, no account app store, open source android apps</sub>

</div>
