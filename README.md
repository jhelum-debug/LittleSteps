# Little Steps

**Small steps. Meaningful progress.**

A free, advertisement-free, offline-first Android study planner that helps learners turn a large backlog into manageable daily actions. Built for any course, examination or personal learning goal — not just one syllabus.

> **Project status:** Early development / alpha. This README introduces the project; the application source and downloadable release are pending publication. Some features described below have been tested in development builds, but are not yet available in this repository.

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

The following is a conceptual preview of the intended beginner-friendly flow, not a screenshot of a released application.

| Home | Study planning | Progress |
| --- | --- | --- |
| Set your goal and dates | Daily study time | Completed lectures |
| Add your first lecture | Playback speed | Activity heatmap |
| See your next action | Practice time | Remaining workload |

The design direction is to use clear everyday language, consistent sliding panels, responsive phone and tablet layouts, accessible controls and smooth transitions. Existing advanced features should remain available without overwhelming new users.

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

## Contributing

Bug reports, accessibility feedback, design proposals and ideas for making study planning easier are welcome through [GitHub Issues](https://github.com/jhelum-debug/LittleSteps/issues). Please do not include private study records, paid course content or credentials in reports. Contribution and build instructions will accompany the source release.

## Licence

The intended project licence is GNU General Public License v3.0. Third-party components retain their own licences; compatibility and notices will be reviewed before source publication.
