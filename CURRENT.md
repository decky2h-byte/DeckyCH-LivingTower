# DeckyCH: Living Tower | Current status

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
