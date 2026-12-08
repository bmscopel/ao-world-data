# Quests

**Everything under `drafts/` is a DRAFT.** These quests were rebuilt by hand from public player guides and checked item ids, not copied from the game's servers. Steps, conditions and lines of dialogue may differ from the original game.

| Folder / file | What it is | Status |
|---|---|---|
| `stock/` | The original start-island quests (`Quests.json`, 62 steps; `QuestRewards.json`), NPC dialogue scripts (`Knubot/`) and NPC behaviour scripts (`NpcScripts/`) from server data | original |
| `dialogue-official/` | NPC dialogue recorded on the official servers: merged tree plus the raw conversations | original, partial |
| `dialogue-test-server/` | NPC dialogue trees recorded on a test copy of the game | original text, partial |
| `mission-texts.tsv` | Mission and quest messages of the game client (category, id, text) | original |
| `drafts/<quest>/` | 87 rebuilt quests: `Quests.fragment.json` (steps), `QuestRewards.fragment.json`, `Knubot/` (dialogue), `NpcScripts/`, `placeholders.json` | **DRAFT** |

## Notes

- Dialogue is partial: the server sends one answer at a time, so only the branches a player picked are known. Player names are replaced by `{name}`.
- In the drafts, `@@TOKEN@@` marks a spawn hash or id that is still unknown. `placeholders.json` lists the tokens of each quest. Nothing was guessed to fill them.
- Formats: quest steps use the fields `Hash`, `Name`, `Action`, `Objective` (`Npc`, `SpecItem`, `WorldItem`, `Count`), `NextStep` and `Reward`. Dialogue scripts are node graphs of NPC text and player answers.
