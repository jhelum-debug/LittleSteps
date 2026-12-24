# Little Steps — Android Study Planner & Backlog Tracker

![Little Steps — Small steps. Meaningful progress.](docs/branding/little-steps-hero-v1.svg)

![Development status: alpha](https://img.shields.io/badge/status-early%20development-orange) ![Platform: Android](https://img.shields.io/badge/platform-Android-7863BE) ![Offline-first](https://img.shields.io/badge/design-offline--first-blue)

**Small steps. Meaningful progress.**

Study Planning & Progress Tracker · Minimal, calm, intelligent.

[Brand identity and design standard](docs/branding/BRAND_STANDARD.md) · [Logo and app icon concept](docs/branding/little-steps-logo.svg)

A free, advertisement-free, offline-first Android study planner that helps learners turn a large backlog into manageable daily actions. Built for any course, examination or personal learning goal — not just one syllabus.

> **Project status:** Early development / alpha. This README introduces the project; the application source and downloadable release are pending publication. Some features described below have been tested in development builds, but are not yet available in this repository.

[Features](#what-little-steps-does) · [Showcase](#design-preview) · [Getting started](#getting-started) · [Privacy](#privacy-and-principles) · [Roadmap](#roadmap) · [FAQ](#frequently-asked-questions) · [Contributing](#contributing)

## Why Little Steps?

A large lecture backlog can make it difficult to decide what to study today. Little Steps aims to turn remaining work and deadlines into manageable daily targets, show measurable progress, and keep the next action visible without requiring a cloud account.

## What Little Steps does

| Area | Development preview |
| --- | --- |
| Plan | Create your own learning goal, backlog deadline and exam date. |
| Organize | Add custom subjects, chapters and lectures. |
| Study | Track study sessions, lecture completion and daily targets. |
| Measure | Review progress, study hours, analytics and activity heatmaps. |
| Personalize | Customize themes, colors, widgets and appearance presets. |
| Stay focused | Explore Study Island, Daily Brief, StandBy and Prajna study-assistance features. |

### A simple learning journey

```mermaid
flowchart LR
    A[Set a goal] --> B[Add your lectures]
    B --> C[Follow daily targets]
    C --> D[Track progress]
    D --> E[Adjust your plan]
    E --> C
```

## Design preview

![Illustrative Little Steps Android study dashboard, dual deadline countdown and study progress heatmap](docs/images/study-concept-indigo-v2.svg)

*Concept illustration with synthetic data; not a screenshot of an available release.*

The following is a conceptual preview of the intended beginner-friendly flow, not a screenshot of a released application.

| Home | Study planning | Progress |
| --- | --- | --- |
| Set your goal and dates | Daily study time | Completed lectures |
| Add your first lecture | Playback speed | Activity heatmap |
| See your next action | Practice time | Remaining workload |

The design direction is to use clear everyday language, consistent sliding panels, responsive phone and tablet layouts, accessible controls and smooth transitions. Existing advanced features should remain available without overwhelming new users.


### Phone, tablet and appearance concepts

![Illustrative dark and light phone study plans and expanded tablet information layout](docs/images/little-steps-phone-tablet-concepts.svg)

### Android widget showcase

![Illustrative dual countdown, weekly progress widget and Daily Brief](docs/images/little-steps-widget-gallery.svg)

### Appearance Studio and focus experiences

![Illustrative Lavender appearance settings, Study Island session and StandBy display](docs/images/little-steps-appearance-focus-concepts.svg)

All images above are static concept illustrations with synthetic values, not screenshots from a released APK. Actual device screenshots, adaptive layout verification and animated recordings are pending.

## Getting started

Public APK and source publication are pending. Follow [GitHub Releases](https://github.com/jhelum-debug/LittleSteps/releases) for actual downloads and version-specific instructions. See the [beginner guide](docs/GETTING_STARTED.md) for the intended study workflow.

## Find the right study workflow

Little Steps is being developed as an Android study planner, lecture backlog tracker, exam countdown and daily study target calculator. It is intended for school students, university learners, self-study and competitive exam preparation, including NEET, JEE, UPSC, CUET, GATE, SSC and banking exams. It is syllabus-independent and does not bundle exam courses or lecture content.

- **Backlog management:** organize pending lectures, chapters, subjects and deadlines.
- **Study productivity:** plan study hours, track lecture completion, review study activity and adjust daily goals.
- **Exam preparation:** countdown widgets, syllabus progress, revision planning and workload estimates are part of the product direction.
- **Android personalization:** home-screen study widgets, adaptive layouts, theme customization, progress rings and appearance presets.
- **Privacy-first learning:** local study data, offline-first operation, no compulsory login and no advertisements.

## Frequently asked questions

**Is Little Steps a NEET backlog tracker?** It is designed to support NEET preparation as well as other examinations and independent learning goals through customizable study workspaces.

**Can I use it offline?** Core study tracking is designed for offline use. Optional future network features must not be required for ordinary tracking.

**Is an APK available?** Public release is pending. Check [GitHub Releases](https://github.com/jhelum-debug/LittleSteps/releases) for published builds when available.

**Is the source code available?** Publication is planned after privacy, security and licence checks. The intended licence is GPL-3.0; this is not a claim that the source is already published.

## Architecture

```mermaid
flowchart TD
    UI[Android UI and widgets] --> B[In-process application bridge]
    B --> E[Local study engine]
    E --> DB[On-device SQLite storage]
    W[Native Kotlin components] --> E
```

- The development preview removes the embedded HTTP server and its localhost port.
- Core study features are intended to work without an internet connection.
- Internet permission is retained for optional future features; no mandatory cloud service is planned.
- Existing web-based UI and Python business logic are being retained during a gradual Kotlin migration.
- A new workspace should start empty. Personal lecture lists, study history and private credentials are not intended to be distributed.

## Development progress

| Milestone | Status |
| --- | --- |
| Universal study workspace and configurable deadlines | Implemented in development preview |
| Serverless Android preview | Built and launched on a physical device |
| Isolated installation alongside original app | Owner-tested |
| Offline operation and data persistence | Owner-tested |
| Core features, widgets and appearance customization | Owner-tested |
| Serverless Preview 1 manual verification | 19 of 19 owner-reported checks passed |
| Native Kotlin calendar calculation | Initial migration implemented |
| Simplified onboarding and sliding settings panel | Preview 3 implementation; full runtime verification pending |
| Full source privacy and dependency licence review | Pending |
| Public source and APK release | Pending |

## Roadmap

- [ ] Publish sanitized source, build instructions and third-party notices.
- [ ] Publish the first alpha APK and reproducible build guidance.
- [ ] Complete a full UI/UX audit and simplify navigation for non-technical users.
- [ ] Unify panels, forms, motion and accessible design components.
- [ ] Migrate study engine modules incrementally to Kotlin while preserving calculations and data.
- [ ] Add automated regression, migration and visual verification.
- [ ] Measure startup time, APK size and memory usage before optimizing.

## Privacy and principles

Little Steps is designed around local ownership of study data, no advertisements, no compulsory account and no mandatory subscription. Optional online capabilities must not make ordinary study tracking dependent on a network connection.

[Privacy and security principles](docs/PRIVACY_AND_SECURITY.md)

## Contributing

Bug reports, accessibility feedback, design proposals and ideas for making study planning easier are welcome through [GitHub Issues](https://github.com/jhelum-debug/LittleSteps/issues). Please do not include private study records, paid course content or credentials in reports. Contribution and build instructions will accompany the source release.

See [contribution guide](docs/CONTRIBUTING.md) for reporting guidance.

## Release history

[Development milestones and release history](docs/RELEASE_HISTORY.md). No public APK release is claimed.

## Licence

The intended project licence is GNU General Public License v3.0. Third-party components retain their own licences; compatibility and notices will be reviewed before source publication.

## Presentation and branding

[Brand standard](docs/branding/BRAND_STANDARD.md) · [README presentation implementation register](docs/PRESENTATION_REGISTER.md)
