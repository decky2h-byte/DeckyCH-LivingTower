# DeckyCH: Living Tower | Current status

**2026-12-06 · Development snapshot, not a release.** Pilot baseline: RimWorld 1.6.4871 rev591, Ideology and Biotech, Tower of the Summoned 0.66 Beta, RimTalk 1.4.9 and Colony Mind 1.7. See [SETUP.md](SETUP.md) for the baseline profile.

| Track | Verified | Still open |
| --- | --- | --- |
| Review.3 playtest | 97/97 C# tests, build and in-game load. Redux created a cooking bill linked to the native job system. Six heroes survived the recorded pilot. | The Living Tower guard declined to activate because its expected method signature did not match the loaded assembly. The raid showed individual retaliation, not coordinated defence. |
| Emergency review.4 | 144/144 core and 14/14 interface checks passed offline. Runtime compiled against pinned RimWorld and Harmony references. | Not tested in the game. Match the exact installed Colony Mind DLL before enabling the guard. Rescue, firefighting, defence and save/reload must be verified on a copy. Emergency response must not wait on the language model. |
| Hero Goals R2 | 40/40 offline checks. The prototype records each native event only once, including across restart, and refuses duplicate evidence. | The in-game evidence adapter is not implemented. Persona and dialogue can suggest goals; only a verified native action may complete one. |
| Automated playtests | Pickle R2: 19/19 offline checks for the test package and report validation. | The automated scenarios have not run inside RimWorld. A successful report-format check is not a successful gameplay test. |
| Production and Director | Redux created cooking work in the pilot. Review.4 includes read-only checks and recommendations for dynamic production and infrastructure needs. | No autonomous construction or research execution verified. Keep one owner per action: Redux owns supported automatic food bills. |
| Native hero progression | Playtests observed dialogue, personal ambitions and councils. | A clean five-hero start without extra colonists and a fully autonomous Tower expedition are not verified. |

**Next playtest:** use a disposable save copy and match the installed dependencies before enabling Emergency review.4. First verify defence, rescue and an in-zone fire, then check save/reload and run the short automated scenarios. Verify outcomes through native jobs and world state, not dialogue. No Workshop release or new public build accompanies this update.

**Коротко по-русски:** review.3 загружался в игру, Redux создал задание на готовку. Для Emergency review.4 подтверждены офлайн-тесты и компиляция; игровой прогон ещё не выполнен. Цели героев и автоматический стенд прошли офлайн-проверки, но исполнение в RimWorld пока не доказано. Следующий прогон только на копии сохранения.
