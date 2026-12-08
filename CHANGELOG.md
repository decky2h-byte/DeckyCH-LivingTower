# DeckyCH: Living Tower | Changelog

## Unreleased

- Adopted the DeckyCH: Living Tower name, subtitle, credo, and package ID.
- Combined the playtest notes and architecture into bilingual entry points and dedicated status, handoff, roadmap, setup, testing and known-issues documents.
- Set the first acceptance targets: five native heroes, manual floor-1 cycle and one autonomous bed.
- Recorded the review.3 playtest: 97/97 C# tests, successful game load, and a native cooking bill created by Redux.
- Prepared Emergency review.4: corrected the guarded integration signature and expanded diagnostics. Core and interface checks passed offline; the in-game Emergency pilot is pending.
- Prepared Hero Goals R2 to prevent duplicate native-event claims and Pickle R2 to reject inconsistent test reports. Both passed offline checks only.
- Pickle R3 passed two of three Windows in-game smoke scenarios (game ticks and a save/reload round trip). The remaining scenario caught an empty test fixture mod.
- Pickle R4 adds an inert test definition, separates file-content changes from metadata-only changes without weakening the main-profile check, and keeps each run’s report separate. Offline checks: 49/49. In-game verification is pending.
- Validated review.4 on Windows: 144/144 core and 14/14 binding checks, runtime compilation and a successful in-game load/tick/save/reload smoke run with Emergency OFF. Enabled Emergency still requires independent verification of the exact Colony Mind assembly.
- Ran isolated playtests with Pickle R4.1 on a separate Windows desktop without stealing focus. The separate treatment prototype passed 12/12 assertions and persisted a real wound treatment. The advisory Director passed 3/3 bed checks, including duplicate suppression and reload.
- This is a documentation update. It does not publish a new build or Workshop release.
