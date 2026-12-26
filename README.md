<div align="center">

<img src="logo.svg" width="96" alt="">

# Magtar

### Tell it what to watch. It checks on your phone and lists what's new.

**Say it once, and stop checking the same sites every day.**

[![Latest release](https://img.shields.io/github/v/release/FreakyAdy/magtar-app?label=release&color=C9432D)](https://github.com/FreakyAdy/magtar-app/releases/latest)
[![Download 171 MB](https://img.shields.io/badge/download-171%20MB-C9432D)](https://github.com/FreakyAdy/magtar-app/releases/latest/download/Magtar-beta.apk)
[![Android 8 or newer](https://img.shields.io/badge/Android-8%2B-335749)](#-quick-start)
[![Price: free](https://img.shields.io/badge/price-free-335749)](#-why-magtar)
[![Status: beta](https://img.shields.io/badge/status-beta-orange)](#-before-you-install)
[![Website](https://img.shields.io/badge/website-live-335749)](https://freakyady.github.io/magtar-app/)
[![Changelog](https://img.shields.io/badge/changelog-1.0.0--beta.1-4B4038)](CHANGELOG.md)

<p align="center">
  <a href="https://github.com/FreakyAdy/magtar-app/releases/latest/download/Magtar-beta.apk"><b>📱 Download for Android</b></a> •
  <a href="https://freakyady.github.io/magtar-app/"><b>🌐 Visit the website</b></a> •
  <a href="#-quick-look">Quick look</a> •
  <a href="#-why-magtar">Why Magtar</a> •
  <a href="#-what-it-can-watch">What it watches</a> •
  <a href="#-how-it-works">How it works</a> •
  <a href="#-quick-start">Quick start</a> •
  <a href="#-your-data">Your data</a>
</p>

<br>

<p align="center">
  <img src="screenshots/1-questions.jpg" width="155" alt="Magtar asking two quick questions, with answers to tap">
  <img src="screenshots/2-brief.jpg" width="155" alt="What Magtar will watch, shown before anything is built">
  <img src="screenshots/3-steps.jpg" width="155" alt="The Steps of the System, one card each">
  <img src="screenshots/4-feed.jpg" width="155" alt="New finds listed in a System's Feed">
  <img src="screenshots/5-systems-dark.jpg" width="155" alt="The list of Systems, in dark mode">
</p>

> **Beta testing.** Tried on one phone only, with Android 16. For people aged 18 and over. The listings in the pictures are made up.

</div>

---

## ⚡ Quick look

An example, from a wish to a System:

```text
You      Design internships in Japan, every weekday morning

Magtar   What kind of design?   Product · UX research · Graphic · Illustration
         Anything to skip?      Unpaid · Sales · Nothing

You      Product and UX research. Skip unpaid.

Magtar   What        Design internships
         Where       Japan
         When        On weekdays at 08:00
         Sources     Web search
         Skip        unpaid
         Notify me   Yes, when something new is found

         [ Build system ]
```

---

## 💡 Why Magtar?

Internships, papers and hackathons turn up on different sites on different days, and checking them all gets old fast. Magtar does the checking.

- **Say it in plain words.** Magtar asks what it still needs to know.
- **See what it will do.** Every Step is a card you can open and change, and a Test run shows real Results before you save.
- **Nothing to host, nothing to pay.** It runs on your phone. No computer and no server of your own.
- **AI only while building.** Scheduled Runs don't use it.
- **Only what's new.** A System never shows you the same Result twice.
- **It finds and links.** It never applies for anything.

---

## 🎯 What it can watch

| Source | What you get | Ask for something like |
| :--- | :--- | :--- |
| **Web search** | Programs, scholarships, events, deadlines, products, news | "Japan exchange programs for undergraduates" |
| **Internshala** | Internships in India | "Web development internships" |
| **Company job boards** | Jobs and internships at Stripe, Databricks, Scale AI, Figma, Cloudflare and Discord | "Product designer jobs at Figma" |
| **arXiv** | New research papers | "Reinforcement learning papers" |

---

## 🧭 How it works

```mermaid
flowchart LR
    subgraph BUILD["1. Build it once, with AI"]
        direction TB
        A["Say what you want"] --> B["Answer a few questions"] --> C["Check the Steps"] --> D["Save"]
    end
    subgraph RUN["2. It runs on your Schedule, without AI"]
        direction TB
        E["Read the Sources"] --> F["Keep what matters"] --> G["Skip repeats"] --> H["Add to the Feed and tell you"]
    end
    BUILD --> RUN
```

---

## 🚀 Quick start

### Install

1. On your phone, tap [**Download Magtar for Android**](https://github.com/FreakyAdy/magtar-app/releases/latest/download/Magtar-beta.apk). If the browser warns that this kind of file can be harmful, choose to keep it.
2. Open the downloaded file. When Android asks, allow your browser to install apps, then tap **Install**. If Play Protect warns that it does not know the app, look under "More details" for "Install anyway".
3. Open Magtar and create an account. Allow notifications and running in the background when asked, or Runs can be late. The first start takes a little longer.

To update, install the newer file over the old one. **Do not uninstall first:** that deletes your chats and Systems.

### Your first System

Type one of these in Chat, answer the questions, then tap **Build system**:

```text
Computer vision papers every Monday at 9
Student hackathons, every Saturday
Data science internships, every weekday morning
```

### Check your download

The SHA-256 of `Magtar-beta.apk`, version 1.0.0-beta.1:

```text
6212b858b57ecbc563d59b501701943d78be06e85e9423d91be2a2fecb280d1b
```

---

## 🔒 Your data

| Where | What goes there |
| :--- | :--- |
| **Stays on your phone** | Your chats, your Systems and what they find |
| **The AI, through OpenCode** | Your messages and the System being built |
| **Search and listing sites** | The search words, and your internet address |
| **Firebase, a Google service** | Your email address and sign-in |
| **GitHub** | A check for a newer version |

No ads and no analytics. Leave private things, such as ID or bank numbers, out of your messages. "Delete account and data" is in Settings. The full details are in [How your data is used](PRIVACY.md).

---

## 🚧 Before you install

- This is a beta. Some things may not work.
- Android 8 or newer, 64-bit only. 171 MB to download, about 545 MB installed.
- The AI is a free service with a limit that people on the same network can share. It may stop for minutes or hours, or be withdrawn.
- Runs happen on your phone, so it must be on and online. Android may delay them, sometimes by an hour.
- Your chats and Systems exist only on your phone. There is no backup.
- The internship listings are mostly for India.

---

## 🤝 Feedback

- **[Report a problem](https://github.com/FreakyAdy/magtar-app/issues/new/choose).** Reports are public, so leave out anything personal.
- **[What changed](CHANGELOG.md)** in each version.
- **[All releases](https://github.com/FreakyAdy/magtar-app/releases)**
- **[Website](https://freakyady.github.io/magtar-app/)**

---

## 📄 Licence

Magtar isn't open source. This repository holds its downloads, not its code. The source code of the parts under the GPL and LGPL is in each release, as `Magtar-source-of-GPL-parts.zip`. The licences of everything in the app are inside it, under Settings, About Magtar, Licences.
