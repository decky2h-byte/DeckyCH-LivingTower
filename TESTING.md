# DeckyCH: Living Tower | Testing

**Evidence rule:** distinguish proposed, validated, started, completed, and persisted. Report PASS / FAIL / NOT TESTED for each specific case. Record exact RimWorld build, mod roster, seed/snapshot, game speed, expected/observed world state and isolated changes. Use copies, not a working campaign. Use redacted results only.

| Case | Expected outcome / proof |
| --- | --- |
| BIRTH-01 | Exactly five hero registry entries and five controllable residents; no placeholder pawn or duplicate after reload. Inspect native passive effects, class, mastery and authority. Standard summon and enrolment are different cases. |
| BIRTH-02 | One native summon when accommodations and resources allow; zero under a blocked condition. Native currency and count agree after reload. |
| FLOOR-01 | Manual first-floor preparation, enter, identify actual start condition, fulfil objective, claim once, return survivors. Record objective, reward delta and pawn IDs. Failure case must not grant rewards. |
| OBS-30 | Observe at days 0/3/10/20/30 without direct commands; log emergency interventions. Sample jobs, training/XP, gear, mood, needs, relationship changes and council outcomes. The run is not a design blocker. |
| BED-01 | Genuine shortage → discussion → a valid location → exactly one blueprint → actual bed → persists. Proposal mode writes nothing. Reject blocked paths, no materials/tech, unsafe map, already pending build, unknown selection, and stale responses. |
| PARTY-01 | A refusal or injury excludes the pawn; a valid candidate can volunteer. Captain and roster verified natively; keep a required reserve at home. |
| GUARD-01 | Malformed/duplicate JSON, wrong save, duplicate response, changed resources, absent hook, disabled model and timeout produce no unintended state changes. Query actual state if acknowledgement is lost. |
| LOAD-01 | Compare 5/10/20 heroes against the same profile: TPS at 1×/3×, VRAM, p50/p95 latency, queue size, invalid/stale responses and actual per-source call counts. Benchmarks are targets, not claims. |
