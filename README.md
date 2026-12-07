# DeckyCH: Living Tower

**Autonomous Heroes Project** · An independent RimWorld 1.6 fan project  
[Русская версия](README_RU.md)

> Every hero has a will. Every choice shapes a destiny.

Five heroes wake up beneath a tower. There's one bed too few. Who notices? Who finds the wood? Who agrees to build it, and who stays with an injured friend instead? In Living Tower, those choices should belong to the heroes.

## Inspired by Pick Me Up: Infinite Gacha

The manhwa *Pick Me Up: Infinite Gacha* inspired the idea of playing as the Master of a tower without treating its heroes as expendable units. We want to see what happens between floors: who teaches a newcomer, who trusts whom after a failed expedition, and who refuses to go back until the wounded are safe.

You are the **Tower Master**. You give the heroes a place to live, open up new opportunities, and decide when to summon reinforcements. The goal is for the heroes to make their own day-to-day decisions, build relationships, and live with the consequences. A conversation only matters to the simulation if it can change what actually happens.

## What we’re building

- **Five heroes, one shelter.** Start with exactly five native *Tower of the Summoned* heroes, with their own classes, passives, and progression. Bring in more only as the shelter can support them.
- **A shelter people can run themselves.** Heroes notice shortages, find or make supplies, and build what they need. The first construction milestone is deliberately small: notice a missing bed, pick a valid spot, place a blueprint, and build it without a direct order.
- **People, not a party roster.** Ambitions, fears, loyalties, and past experiences should shape who trains for what, who mentors whom, and who volunteers for an expedition.
- **Expeditions with consequences.** Heroes should choose a captain, prepare gear, and decide whether to climb. An injured party may retreat, treat its wounded, and change tactics. Defeat and death are part of the story, not outcomes the mod erases.

## How it works

Living Tower is a separate integration mod. It builds on RimWorld’s native jobs and *Tower of the Summoned* progression without modifying the original mods. A local language model can help heroes weigh options and explain their choices. The game checks what is possible and carries it out: a hero saying “I built the bed” is not proof that the bed exists. Emergency response should work even when the language model is unavailable.

## What’s available now

**[Emergency review.4 source preview](https://github.com/decky2h-byte/DeckyCH-LivingTower/releases/tag/v0.1.0-review.4)** is available for code review and isolated build verification. Under **Assets**, choose `DeckyCH-LivingTower-0.1.0-review.4-source.zip`, not GitHub’s automatically generated archives.

Review.3 loaded in RimWorld, and Colony Manager Redux created a native cooking bill in the pilot. Emergency review.4 compiled and passed offline checks; it has **not** been tested in-game. The five-hero start, autonomous construction, and a fully autonomous floor run are still goals, not shipped features. There is no playable public build or Workshop release yet.

[Current status](CURRENT.md) · [Architecture](ARCHITECTURE.md) · [Roadmap](ROADMAP.md) · [Setup](SETUP.md) · [Testing](TESTING.md) · [Contributing](CONTRIBUTING.md)

## Help us test it

C# and Harmony developers, mod authors, translators, and playtesters are welcome. A useful first contribution: follow the build instructions in the named ZIP on an isolated profile, then tell us your RimWorld and Harmony versions and the first step that failed, or confirm that it built. Please don’t share private saves, logs containing personal data, or third-party mod files.

**Package ID:** `deckych.livingtower` · **Intended Steam Workshop title:** DeckyCH — Living Tower.

This independent project is not affiliated with *Pick Me Up: Infinite Gacha*, Ludeon Studios, or the authors of its dependencies. The manhwa is an inspiration, not a source of assets. We distribute only our original materials; get dependencies from their authors. MIT is proposed for our original code, pending adoption.
