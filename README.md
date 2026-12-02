<h1 align="center">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
<img src="assets/hero-light.svg" alt="Tofeek Poswal. Offline-first Android apps. Your data belongs on your device." width="100%">
</picture>
</h1>

<p align="center">
I build offline-first, user-owned Android apps that keep your data on your device.
</p>

<p align="center">
<a href="https://github.com/officialtofeekposwal?tab=followers"><img src="https://img.shields.io/github/followers/officialtofeekposwal?style=flat&color=14B8A6&labelColor=0F1626" alt="GitHub followers"></a>
<a href="https://github.com/officialtofeekposwal/tonalis/stargazers"><img src="https://img.shields.io/github/stars/officialtofeekposwal/tonalis?style=flat&label=Tonalis%20stars&color=38BDF8&labelColor=0F1626" alt="Tonalis stars"></a>
<a href="https://github.com/officialtofeekposwal/poswal-orbit/stargazers"><img src="https://img.shields.io/github/stars/officialtofeekposwal/poswal-orbit?style=flat&label=Orbit%20stars&color=8B7CFF&labelColor=0F1626" alt="Poswal Orbit stars"></a>
<a href="https://github.com/officialtofeekposwal/PoswalNoor/stargazers"><img src="https://img.shields.io/github/stars/officialtofeekposwal/PoswalNoor?style=flat&label=Noor%20stars&color=FFC857&labelColor=0F1626" alt="Poswal Noor stars"></a>
</p>

<p align="center">
<a href="#about">About</a> ·
<a href="#projects">Projects</a> ·
<a href="#stack">Stack</a> ·
<a href="#how-i-work">How I work</a> ·
<a href="#activity">Activity</a> ·
<a href="#contact">Contact</a>
</p>

## About

I build Android apps that work without accounts, ads, or surveillance—keeping user data on the device.

Right now, I am focused on **Tonalis**, an open-source music player for Android designed as an ad-free alternative to Apple Music and Spotify with premium features, alongside maintaining **Poswal Orbit** and **Poswal Noor** and exploring Android system internals and Kotlin 2.x.

Ask me about Kotlin, Jetpack Compose, Media3, Flutter, Dart, SQLite (Room & Drift), local-first architecture, and state management.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Projects

| Project | Focus | Core Stack | Status | License |
| :--- | :--- | :--- | :--- | :--- |
| **[Tonalis](https://github.com/officialtofeekposwal/tonalis)** | Ad-free hybrid Android music player | Kotlin, Compose, Media3, Room, Koin | Active development | GPL-3.0 |
| **[Poswal Orbit](https://github.com/officialtofeekposwal/poswal-orbit)** | Offline habits, tasks & notes | Flutter, Dart, Riverpod, Drift | CI builds; device QA | MIT |
| **[Poswal Noor](https://github.com/officialtofeekposwal/PoswalNoor)** | Offline Islamic reference app | Kotlin, Compose, Room, Hilt | Active maintenance | MIT |
| **[Super Apple Design](https://github.com/officialtofeekposwal/super-apple-design)** | HIG skill pack for AI coding tools | Markdown, Cursor, AGENTS.md | Pre-release | MIT |

### Tonalis

<a href="https://github.com/officialtofeekposwal/tonalis"><img src="assets/card-tonalis.svg" alt="Tonalis: ad-free Android music player. Illustration of an animated audio waveform inside a glowing ring." width="100%"></a>

An open-source music player for Android built as an ad-free alternative to Apple Music and Spotify, with premium features.

- **Architecture:** Kotlin, Jetpack Compose (Material 3), Media3 (`ExoPlayer` & `MediaSession`), Room, Koin, and `KTagLib`.
- **Features:** Unites local audio (`MediaStore` + `KTagLib`) and self-hosted `OpenSubsonic` servers with a clean dark/AMOLED UI and audiophile DSP.
- **Privacy:** Open-source and ad-free with no tracking or forced accounts.
- **Status:** Currently in active development (`minSdk` 28 / `targetSdk` 36).

[Repository](https://github.com/officialtofeekposwal/tonalis) · GPL-3.0 license

### Poswal Orbit

<a href="https://github.com/officialtofeekposwal/poswal-orbit"><img src="assets/card-orbit.svg" alt="Poswal Orbit: habits, tasks, notes. Illustration of the app logo with a small planet circling it." width="100%"></a>

Habits, tasks, and notes in one offline Android app—habits in the inner orbit, tasks in the outer one, and notes holding the day together.

- **Architecture:** Flutter and Dart with Riverpod state management, Drift (SQLite), `go_router`, and Kotlin Android widgets.
- **Features:** 4:00 AM day rollover, consistency scores, optional streak freezes, natural-language task parsing (`"Pay rent tomorrow 4pm"`), and English/Hindi/Urdu RTL support.
- **Privacy:** No accounts and no analytics; release builds do not request the `INTERNET` permission.
- **Status:** Automated CI tests and WCAG AA contrast checks pass; real-device verification is in progress (iOS code is unverified without a Mac). [CI debug build steps](https://github.com/officialtofeekposwal/poswal-orbit/blob/main/docs/INSTALL_DEBUG_APK.md)

[Repository](https://github.com/officialtofeekposwal/poswal-orbit) · MIT license

### Poswal Noor

<a href="https://github.com/officialtofeekposwal/PoswalNoor"><img src="assets/card-noor.svg" alt="Poswal Noor: an offline Islamic app. Illustration of a compass with a swinging needle and a crescent moon." width="100%"></a>

An offline Islamic reference app for Android written in Kotlin with Jetpack Compose and Material 3.

- **Architecture:** Kotlin, Jetpack Compose, Material 3, Room, Hilt, Paging 3, and Glance home-screen widgets.
- **Features:** Complete Quran (6,236 ayahs in 114 surahs) and 14,060 Hadith records (Sahih al-Bukhari & Sahih Muslim) in Arabic with English, Hindi, and Urdu translations, plus on-device prayer times (38 cities), Qibla compass, dhikr/tasbih tools, and a Hijri calendar.
- **Privacy:** The app manifest declares no permissions and does not request `INTERNET`.
- **Status:** Text sources and licenses are documented in `DATA_SOURCES.md` (with a few items marked unverified).

[Repository](https://github.com/officialtofeekposwal/PoswalNoor) · MIT license

### Super Apple Design

<a href="https://github.com/officialtofeekposwal/super-apple-design"><img src="assets/card-super-apple-design.svg" alt="Super Apple Design: a skill pack for AI tools. Illustration of four stacked panes lifting one after another." width="100%"></a>

A portable set of design instructions and workflows for AI coding tools such as Claude Code, Cursor, Codex, and Windsurf.

- **Architecture:** Markdown skill files (`apple-design-universal` and `design-workflow`), a Cursor rule file, and `AGENTS.md`.
- **Features:** Encodes Apple Human Interface Guidelines in plain language alongside a four-phase routine: direction, build, test, and review.
- **Distribution:** Includes an install script that places skills in the right folder for each tool (and optionally clones seven upstream skills via `--with-upstream` without copying their code).
- **Status:** Not affiliated with Apple; no tagged release yet.

[Repository](https://github.com/officialtofeekposwal/super-apple-design) · MIT license

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Stack

<img src="assets/stack.svg" alt="Twelve chips in three symmetric rows: Flutter, Dart, Kotlin, Compose, Media3, Riverpod, Koin, Hilt, Room, Drift, KTagLib, and Actions." width="100%">

| Layer | Technologies | Used In |
| :--- | :--- | :--- |
| **UI & Frameworks** | Kotlin, Jetpack Compose, Material 3, Flutter, Dart | Tonalis, Poswal Noor, Poswal Orbit |
| **Audio & Media** | Media3 (ExoPlayer, MediaSession), KTagLib | Tonalis |
| **State & DI** | Riverpod, Koin, Hilt | Poswal Orbit, Tonalis, Poswal Noor |
| **Local Storage** | Room, Drift (SQLite) | Tonalis, Poswal Noor, Poswal Orbit |
| **Navigation & Widgets** | go_router, Paging 3, Glance, home_widget | Poswal Orbit, Poswal Noor |
| **CI/CD & Tooling** | GitHub Actions, Python | Poswal Orbit, Tonalis, Poswal Noor |

<details>
<summary>Additional notes on secondary & platform code</summary>

- **Orbit Android & iOS widgets:** Kotlin on Android; Swift on iOS (not verified on a physical device).
- **Noor content pipeline:** Python scripts build the bundled offline SQLite database.

</details>

## How I work

- **Local-first by default.** Apps keep user data on the device and work without accounts or constant connectivity.
- **Test the logic that matters.** Core state, schedules, streaks, and data paths are backed by automated tests and CI checks.
- **Honest verification.** Unverified targets (such as iOS builds without a Mac) and unverified data sources are stated plainly.
- **Calm interfaces.** Sentence-case copy, no emoji clutter in UI, and respect for reduced-motion and contrast standards.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Activity

<p align="center">
<img src="profile-3d-contrib/profile-night-view.svg" alt="3D GitHub contribution graph" width="100%">
</p>

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Contact

| Channel | Link |
| :--- | :--- |
| **GitHub** | [officialtofeekposwal](https://github.com/officialtofeekposwal) |
| **Issues** | [Tonalis](https://github.com/officialtofeekposwal/tonalis/issues) · [Poswal Orbit](https://github.com/officialtofeekposwal/poswal-orbit/issues) · [Poswal Noor](https://github.com/officialtofeekposwal/PoswalNoor/issues) |
| **Email** | [workwithtofeek@gmail.com](mailto:workwithtofeek@gmail.com) |
| **Instagram** | [officialtofeekposwal](https://instagram.com/officialtofeekposwal) |
