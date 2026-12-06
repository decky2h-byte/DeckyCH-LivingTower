# DeckyCH: Living Tower | Architecture

## 1. Owners, inputs, and execution

One integration mod, `deckych.livingtower`, on RimWorld 1.6. No replacements for upstream DLLs, Defs, game files, or save internals. RimWorld owns jobs, movement, work priorities and map validity; Tower owns the hero registry, summon costs, passives/classes/masteries, floor objective, rewards and outcomes. Colony Mind manages its existing household/council/home defence behaviour. RimTalk and Expand Memory own narrative and memories; Diary is a chronicle. For each domain, use one writer: no second automatic equipment picker, task scheduler or combat controller for the same pawns.

**Snapshot → candidates → discussion → validation → native execution → observed result.** Observation/proposal mode is the default. Execution is opt-in by action class. The model sees only facts and bounded candidates, then returns an ID with a reason; it never supplies executable commands, paths, coordinates, costs, or a supposed outcome. Emergency care, hunger, work, threat response and battle ticks do not require a model.

The snapshot includes stable IDs scoped to the current save and map, revisions, availability, injuries, gear, waking/working state, rooms, supply, threats, and registered heroes. Candidate ranking uses deterministic feasibility and scarce-resource reserves; relationships, talents, consent, fear and ambition rank feasible alternatives. Untrusted chat, memories, and diary text cannot add verbs or authority. Allow a genuine refusal or abstention. Report the actor, source, who agreed, and what actually happened.

## 2. First vertical slice: one bed

Measure accessible designated regular beds against current residents; count medical rooms and pending builds separately. Offer up to a few pre-validated placements inside a Master-approved zone. Check the building definition, tech, material budget after accepted plans, permitted footprint, reachability, path obstruction, current threats, and a capable builder. Keep at most one active bed intent; use hysteresis/cooldown for recurring shortages. The council may pick, postpone, or refuse a candidate. Before execution, re-read world state and add one native blueprint, never spawn a finished bed. Vanilla construction completes it. Evidence: candidate → blueprint ID → building → available bed after save/load. Invalid/stale plans produce no state change.

For research, choose among legitimate projects with prerequisites and a suitable bench; do not interrupt progressing work without a reason. For production, deduplicate native bills and check existing stock, jobs, power and supplies. For summons, the Master controls whether to summon; the mod can recommend staying below bed, food, medical, and staffing limits.

## 3. Native heroes and floor adapter

A standard new hero uses Tower's real summon path. The current build also has native enrolment for adults; it is a useful diagnostic but must not be reported as a native summon. Do not copy pawns, fabricate hero records, or delete vanilla starters from living saves. If a normal scenario cannot yield exactly five actual summons, prototype a new-save-only starter using native rites and cooldowns. Test idempotency after loading.

On a pinned Tower build, inspect and verify native candidates such as `Summoning.BlockReason/Perform`, `HeroEnrollment.Blocked/Enroll`, `HeroClasses.Blocked/Choose`, `TowerParty.Members/AssignmentBlocked/LaunchBlocked`, `TowerDeployment.Blocked/Send`, and `ExpeditionGate.QueueStart/Claim/CloseRun`. Names were observed in binary metadata, not approved as stable APIs. Verify exact signatures, preconditions, results, and readback. A menu action is not a safe write API. A missing hook disables that function with a reason; never mutate internal fields as a fallback.

Squad readiness combines consent, class coverage, trust, equipment, health, fatigue, and who stays to cover the refuge. The captain is not the Colony Mind leader. Mission state: available → prepared → entering → objective active → win/loss → reward if earned → exit → recovery. Track objective and survivors on the exact native map. A win is not a claim or return. Preserve native exit locks and deaths; handle rescue/retreat only where supported. Start with a single arena objective, not universal autonomous combat. Do not mark an arena as a home map to reuse base AI.

## 4. Guards and load

Own action channel: strict JSON/schema, no unknown/duplicate keys, IDs and enums from the active snapshot, expiry, cancellation and live revalidation. Closed action allowlist and per-action cost ceilings; no destructive or irreversible changes in the first prototype. Record Proposed/Accepted/Started/Confirmed/Rejected/Unknown. On Unknown, read back before acting again. Use save/map/action/resource scoped deduplication and one active operation on a resource. Serialize our component separately; do not assume safe uninstall while active work exists. Placement, enqueueing, reward and resource changes must be idempotent on reload.

Keep the known local Qwen 2.5 14B / 16384 baseline. One integration request at a time; event-triggered after facts materially change; reserve provider time for interactive RimTalk. Start with at most one new council decision per game day, with separately counted exceptions, not one call per pawn. Compare smaller structured prompts in isolated trials, not by changing the baseline. Do not assume RimTalk can pass JSON Schema. [Ollama structured outputs](https://docs.ollama.com/capabilities/structured-outputs).

## 5. Source evidence and boundaries

[Colony Mind](https://steamcommunity.com/sharedfiles/filedetails/?id=3816842855): `HandlersC.Build` works from existing plans; `Council.AnswerProposal` leaves new placement to the Master; `Research` uses the selected project; `MindMissions` handles RimWorld quests, not Tower teams. `MindJson` can salvage some partial replies, which is not the execution contract above. `councilDryRun` is not a global no-write switch. [Tower of the Summoned](https://steamcommunity.com/sharedfiles/filedetails/?id=3823546295): available definitions and metadata disagree with some documentation about the number of floors and start mode; see [known issues](KNOWN_ISSUES.md). No third-party source or binary is redistributed.
