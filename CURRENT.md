# DeckyCH: Living Tower | Current status

## December 12–13, 2026 | RimWorld 1.7 playtest

**Development update, not a release.** Tested in isolated profiles on **RimWorld 1.7.5028 rev893**. The public review.4 source preview is unchanged; its earlier 1.6 verification is preserved below. No new binary or Workshop release accompanies these notes.

The campaign goal remains: start with exactly five native *Tower of the Summoned* heroes, build a working colony, clear floor 15 of **ISEKAI Tower of Gods** and bring all five home alive. The kobold dungeon is a separate objective. The current party survived and returned, but the dungeon and floor 15 are still open.

| Track | What we observed | What is not proved |
| --- | --- | --- |
| Five-hero start ([#1](../../issues/1)) | A bounded summon test produced five native level-1 heroes, one 2★ and four 1★. The same five persisted after reload; no sixth was created. | Full autonomous startup and the complete native class/passive/mastery matrix. |
| Portal, loot and rewards ([#2](../../issues/2), [#10](../../issues/10)) | Auto-clear worked in test encounters. A separate controlled run collected both chests and all 11 visible floor stacks. In a separate portal fixture, the same five IDs returned and all seven tracked inventory deltas matched. | Unassisted loot and exit, reward confirmation across maps, and simultaneous natural entry. In the manual D-rank kobold run, selecting five still resulted in a **3+1+1** arrival and contact before the whole party arrived. All five returned alive. |
| Hero progression ([#4](../../issues/4), [#9](../../issues/9)) | A model-selected *Steady Aim* purchase and its point spend persisted in a scoped test. Researching and mining produced experience outside the Tower. Separate saved-state checks confirmed two native core uses at +700 XP each and persisted level gains. | The 63 stat points in the manual run were spent by the operator. Autonomous stat allocation, class talents and gacha talents are separate acceptance cases. |
| Colony and combat ([#3](../../issues/3), [#5](../../issues/5), [#6](../../issues/6)) | The bare-start observation ended in a wipe, so the later playtest used a prepared shelter. A bounded bed test reached actual construction; it does not prove a self-running colony. In the current run the colony added storage, cooking, farming, treatment and research capacity. Pausing to place the ranged heroes helped close a slime contract. A prior agreement produced a shield in combat without waiting for another model response. | Reliable resupply, research continuity, and home defence that protects patients and resumes work without Ollama. Some dialogue took 30–55 seconds; an accepted or spoken order is not evidence that a job started or finished. |

**Evidence boundary:** four read-only checks of existing saves and logs passed. They were not four new in-game runs. Portal jobs in the fixture were forced; some chest/exit actions were orchestrated; none of those results is a claim of end-to-end autonomy. No original saves, raw logs or third-party files are published here.

### What changes in the next test

1. **Entry and recovery.** Separate gathering, packing, transfer and arrival for each hero ID; record the first point of enemy contact. Asynchronous entry can still be safe, but only call it synchronous if all five appear on the same tick. Gather before committing, pause at contact, keep the party near the entrance until assembled, and treat injuries before taking another room or floor.
2. **Home defence without model inference.** Try [Search and Destroy – Reworked](https://steamcommunity.com/sharedfiles/filedetails/?id=3812804328) on a copy, with one owner of automatic Draft and pursuit disabled. Pass only if the patient stays out of combat, treatment and player orders are respected, and the defenders resume real work. The mod author declares 1.7; compatibility with this profile and save behaviour are **not tested**. [Better Pawn Control Forked](https://steamcommunity.com/sharedfiles/filedetails/?id=3724294345) is a fallback for manual shelter, not another combat controller.
3. **Stale and duplicate progression.** Check hero ID, progression system, branch and state revision, not just point balance. A valid action applies once. A late reply after manual spending and duplicate replies after reload must leave the relevant state unchanged. Verify the actual stat/skill change and persistence.
4. **Keep the base developing.** Maintain food, medicine, heat, useful work and downtime for all five. Keep a backup for treatment, cooking and research; confirm actual research progress rather than a priority number. If stock replenishment remains a problem, test just one healroot target with [Colony Manager Redux](https://steamcommunity.com/sharedfiles/filedetails/?id=3310027356). Do not add a competing magic or job system just to cover a narrow gap.

**Integration direction:** retain *Tower of the Summoned* for native recruitment and stars; use the tested ISEKAI suite for classes, dungeons and Tower of Gods where possible. Do not remove the original Tower content until a summon-only setup is verified. Keep tactical and emergency actions local to the game; let the model support deliberation, personality and role choices. No mods were installed as part of this documentation update.

**Коротко по-русски:** проверили пятерых нативных героев, отдельные действия прокачки, подбор добычи и возврат через портал. В естественном входе группа разделилась; все выжили, но логово и 15-й этаж ещё не пройдены. Следующие проверки на копии: безопасный вход пятёркой, оборона без Ollama и защита от повторной траты очков. Search and Destroy пока кандидат, а не проверенная замена.

## December 9, 2026 | Previous source-preview baseline

**2026-12-09 · Development snapshot, not a release.** Pilot baseline: RimWorld 1.6.4871 rev591, Ideology and Biotech, Tower of the Summoned 0.66 Beta, RimTalk 1.4.9 and Colony Mind 1.7. See [SETUP.md](SETUP.md).

We are at **isolated in-game integration testing**, not at a fully autonomous campaign. A successful dialogue or action-handler response is not proof of an in-game result.

| Track | Verified | Still open |
| --- | --- | --- |
| Review.3 playtest and production | 97/97 C# tests, build and in-game load. Redux created a cooking bill tied to the native job system. Six heroes survived the recorded pilot. | The raid showed individual retaliation, not coordinated defence. Keep Redux as the sole owner of supported automatic food bills. |
| Emergency review.4 | 144/144 core and 14/14 binding checks passed on Windows. The runtime compiled against the pinned references and loaded, advanced ticks and reloaded a disposable save with Emergency **OFF**. | The installed Colony Mind assembly still needs independent verification before activation. A separate OFF fixture retains 94 history entries; it has not been launched. Enabled Emergency, rescue, firefighting and defence are not verified. |
| Automated playtests | R3 passed 2/3 Windows smoke scenarios. R4 added an inert fixture and retained primary-profile integrity checks (49/49 offline). The R4.1 runner has since advanced ticks and saved/reloaded isolated Windows copies in a separate desktop without stealing focus. | These are smoke and bounded scenario results, not full campaign or feature acceptance. |
| Treatment prototype | Separate prototype passed 12/12 assertions in RimWorld. A controlled ExpandActions request assigned a real treatment job, and the resulting wound treatment persisted in the save. Invalid explicit targets were rejected without retargeting. | Not merged into review.4. A naturally generated local-model treatment decision has not been verified end to end. |
| Director | Bed scenario passed 3/3 in advisory mode: identified a one-bed shortage, withheld a duplicate suggestion once a test fixture placed a blueprint, and retained that result on reload. | The test fixture, not Director, placed the blueprint. Autonomous construction and research execution are not verified. |
| Hero goals and Tower | Local model responses and an in-game round-memory update were observed. Hero Goals R2 passed 40/40 offline checks for evidence handling. | Neither goal completion from a native action nor a clean five-hero start and autonomous floor expedition has been verified. |

**Next gate:** independently verify the exact Colony Mind assembly and its integration points. Then enable Emergency only on a disposable copy and verify defence, rescue, firefighting and save/reload through native jobs and world state. No new build, Workshop release or changes to the main save accompany this update.

**Коротко по-русски:** мы на этапе изолированных испытаний в RimWorld. Review.4 загружается и переживает повторную загрузку с выключенным Emergency. В отдельном прототипе герой реально вылечил рану, а Director заметил нехватку койки и перестал её предлагать после появления тестового чертежа. Это ещё не автономное строительство, оборона или прохождение Башни. Следующий шаг — независимая сверка установленной сборки Colony Mind перед включением Emergency на копии.
