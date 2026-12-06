# DeckyCH: Living Tower | Reproduction setup

This pins a research baseline, not a released mod or a full install guide. Create a test profile and a separate save before changing any options. Pin the exact mod builds used; do not update major versions mid-test.

- RimWorld 1.6.4871 rev591 with Ideology, Biotech, and [Harmony](https://steamcommunity.com/sharedfiles/filedetails/?id=2009463077).
- [Tower of the Summoned — Beta](https://steamcommunity.com/sharedfiles/filedetails/?id=3823546295), 0.66 1.6 variant; [RimTalk](https://steamcommunity.com/sharedfiles/filedetails/?id=3551203752) 1.4.9; Expand Memory, ExpandActions; [Chat Orders & Colony Mind](https://steamcommunity.com/sharedfiles/filedetails/?id=3816842855) 1.7; Free-ish Will, Vanilla Aspirations Expanded, AutoArm and Diary. The playtest profile also listed Vanilla Expanded Framework and Progress Renderer; their necessity is not established.
- Baseline is the existing local `infinite-tower:latest` alias built from Qwen 2.5 14B with `num_ctx 16384`. Keep that alias; it is not the mod's package ID. One baseline measurement showed about 11 GB and 100% GPU on a 16 GB RTX 5070 Ti, not sustained in-game load.

If reproducing the alias on a fresh machine, [Ollama Modelfile reference](https://docs.ollama.com/modelfile):

```text
FROM qwen2.5:14b
PARAMETER num_ctx 16384
```

With a locally saved Modelfile: `ollama create infinite-tower -f Modelfile`. Check using `ollama ps` after a local prompt. In RimTalk, select a local provider at `http://localhost:11434`; if the particular provider explicitly uses OpenAI-compatible chat completions, its chat endpoint is `http://localhost:11434/v1/chat/completions`. Keep working connector settings unchanged until testing that layer; never post credentials. See [Ollama context](https://docs.ollama.com/context-length).

Record which layers are active in Status. Compare one variable at a time. Do not run two autonomous gear selectors; test AutoArm versus Colony Mind fetch settings on a copy. Do not use the dev setup for acceptance of exact hero count. Use a single request at a time for new integration work and observe scaling before enabling heavier dialogue or councils.
