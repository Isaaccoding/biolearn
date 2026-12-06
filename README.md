> **Switching back from Guard?** Guard and BioLearn share the bundle identifier `com.biolearn.BiologyApp`. BioLearn 8.11 (121) is older than Guard 9.0 (1), so delete Guard in **AltStore → My Apps** before installing BioLearn; installing over it is not a downgrade.

<div align="center">

<img src="assets/icon.png" width="112" alt="BioLearn app icon">

# BioLearn

**Learn biology one small discovery at a time.**

Short guided lessons, interactive labs and a Duolingo-style path through cells,
genetics, evolution, ecology and more.

[![Latest release](https://img.shields.io/github/v/release/Isaaccoding/biolearn?style=flat-square&label=latest)](https://github.com/Isaaccoding/biolearn/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/Isaaccoding/biolearn/total?style=flat-square&label=downloads)](https://github.com/Isaaccoding/biolearn/releases)
[![Platform](https://img.shields.io/badge/iOS-17%2B-black?style=flat-square&logo=apple&logoColor=white)](https://github.com/Isaaccoding/biolearn/releases/latest)
[![Platform](https://img.shields.io/badge/Android-5.0%2B-3DDC84?style=flat-square&logo=android&logoColor=white)](https://github.com/Isaaccoding/biolearn/releases/tag/v7.8.3-android)
[![Changelog](https://img.shields.io/badge/changelog-view-informational?style=flat-square)](CHANGELOG.md)

### [⬇ iPhone (IPA)](https://github.com/Isaaccoding/biolearn/releases/latest/download/BioLearn.ipa) · [⬇ Android (APK)](https://github.com/Isaaccoding/biolearn/releases/download/v7.8.3-android/BioLearn-android.apk)

</div>

---

## Why BioLearn?

Biology is huge, and most study apps hand you a wall of text. BioLearn breaks it into
three-minute lessons with one idea each: read a short explanation, answer a few questions,
and see the concept again in a quiz later. XP, streaks and hearts keep the habit going
without turning it into a job.

## Features

- **88 guided lessons** across 10 topics — cells, genetics, evolution, the human body, ecology, microbiology, botany, zoology, neuroscience and biochemistry — each with 10–15 questions.
- **Six interactive labs** — natural selection, diffusion, photosynthesis, Punnett grids, enzyme kinetics and osmosis, each with a live simulation.
- **A path that unlocks as you learn** — unit banners, completed/current/locked nodes, daily goals, levels, gems, hearts and 12 achievement badges.
- **Field Lens** — photograph a leaf, flower, tree or fruit and get a Pl@ntNet identification with a shareable field card.
- **Plant hunt** — a location-aware outdoor hunt with field clues, 7 biomes, 75 species and a dated field journal.
- **Live jogging** — GPS routes with 5–40 km goals, pace, calories and a Lock Screen Live Activity.
- **AI biology tutor** — chat with an AI tutor, or share a link, video or article from another app and get a biology explanation. Bring your own provider key; BioLearn Free works with no key.
- **52 languages**, including right-to-left layouts, plus light/dark themes, Face ID lock, Home Screen widget and automatic backups.

The **Android build** is a full Flutter port on the same design system: ink-black actions on warm
paper, the same 88 lessons and 1,055 questions, all six interactive labs, missions, ranks and a
gems economy. It also carries the world features — **Plant Hunt** (seven biomes, GPS, a 70-species
field guide and a journal), **Field Lens** (photo identification with Pl@ntNet), **Jog** (5K to 40K
with GPS pace and XP) and **Ask Bio** (an AI tutor on your own provider key). Sign-in with sync,
reminder notifications, the Face ID lock, the Home Screen widget, the jogging Live Activity, the
share extension and the 52 translated interfaces are iOS-only for now.

## Install

### Android

1. Download [`BioLearn-android.apk`](https://github.com/Isaaccoding/biolearn/releases/download/v7.8.3-android/BioLearn-android.apk) on your phone.
2. Open the file and allow **Install unknown apps** for your browser or file manager if Android asks.
3. Launch BioLearn, pick a name and start the first lesson.

No account, no sign-up and no internet needed — the whole course is inside the APK.

### iPhone

> The IPA is **unsigned**. iOS will only run it after it is signed with your own Apple ID.

1. Download [`BioLearn.ipa`](https://github.com/Isaaccoding/biolearn/releases/latest/download/BioLearn.ipa).
2. Sign and install it with [AltStore](https://altstore.io), [SideStore](https://sidestore.io) or [Sideloadly](https://sideloadly.io).
3. On the iPhone, open **Settings → General → VPN & Device Management** and trust your developer profile.

Free Apple IDs re-sign every 7 days; a paid Apple Developer account gets a year.

### Add BioLearn to AltStore

AltStore and SideStore can follow this repository as a source, so each new build
shows up as an update instead of a manual download:

```
https://raw.githubusercontent.com/Isaaccoding/biolearn/main/altstore.json
```

In AltStore open **My Apps → + → Add Source**, paste the link, then install
BioLearn from the **BioLearn builds** source. SideStore takes the same link under
**Sources → +**. Every published build is listed with its version, size and what
changed.

The same source also carries **Stride** and **TikCatch**. TikCatch is an iPhone
client for a self-hosted TikTok/Facebook catcher, so its server must be running on
the same Wi-Fi before you use it.

## Requirements

| | iPhone | Android |
|---|---|---|
| Platform | iOS 17.0 or later | Android 5.0 or later |
| Size | ~50 MB | ~23 MB |
| Package | `com.biolearn.BiologyApp` | `com.biolearn.biologyapp` |
| Languages | 52 interface languages | English course, shared with iOS |
| Price | Free | Free |

## What's new

Every release lists what was **added**, what was **fixed** and when it shipped.
See [CHANGELOG.md](CHANGELOG.md) for the full history, or
[browse all releases](../../releases) for older builds.

## About this repository

This repository is a download page, not the source. BioLearn, Stride and TikCatch
are built locally and only their finished IPA assets (plus the BioLearn Android APK)
are uploaded as release assets — there are no source folders, project files or
signing credentials here.

## Questions

- **Do I need a Mac?** No. You only need an iPhone and one of the signing tools above.
- **Does my progress sync between devices?** No. Progress, streaks and backups stay on the device, per account.
- **Something looks broken?** Open an issue with your iPhone model and iOS version.

## Disclaimer

BioLearn is an independent learning project. It is not affiliated with, endorsed by or
connected to Duolingo, Inc. or Pl@ntNet.
