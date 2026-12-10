# AO World Data

Facts about the NPCs of the game Anarchy Online: which spawn point is which NPC, what body it wears, its levels, size, speed, stats, weapons, where named NPCs stand, and what they drop.

Released into the public domain (Unlicense, see LICENSE). Use it for anything; no credit needed.

## Files

All files are UTF-8, tab-separated, with one header line.

| File | Rows | What it holds |
|---|---|---|
| data/spawn-names.tsv | 3241 | Spawn hash (per playfield) to NPC name, body (MonsterData) and levels. |
| data/spawn-bodies.tsv | 1098 | Body (MonsterData) seen for a spawn hash. |
| data/npcs.tsv | 2242 | Every NPC name seen: bodies (MonsterData), levels and playfields. |
| data/npc-size-speed.tsv | 5787 | Scale (percent) and run speed by name and level. |
| data/npc-stats.tsv | 5568 | Other stats by name (stat number = AO stat id). |
| data/npc-health.tsv | 745 | Health by name and level. |
| data/npc-credits.tsv | 181 | Credits on corpses. |
| data/npc-weapons.tsv | 113 | Weapon items NPCs attacked with, by name. |
| data/spawn-weapons.tsv | 360 | Weapons per spawn hash. |
| data/named-spots.tsv | 82 | Spots of named NPCs. |
| data/named-bosses.tsv | 100 | Named / dyna bosses: names ('/'-separated), coords ('x z' pairs), level, respawn. |
| data/map-pins.tsv | 701 | Map pins (dynas, bosses, NPCs). |
| data/drops.tsv | 291 | Loot by mob. |
| data/documented-stats.tsv | 41 | Documented boss values. |
| data/passive-families.tsv | 19 | Families that do not aggro, up to a level. |
| data/monsterdata.tsv | 1470 | Body records (MonsterData) in the game client, with their names. |
| data/template-looks.tsv | 655 | Look stats per NPC template. |

## Quests

See `quests/README.md`: original start-island quests, recorded NPC dialogue, client mission texts, and 87 rebuilt quests that are **drafts**.

## Recovered

See `recovered/README.md`: NPC dialogue packs, recorded NPC behaviour and server tables that a game-server project once held and later removed.

## Terms

- **playfield**: the zone id as the game uses it. Ids of 1,000,000 and above are dungeon instances.
- **hash**: the 4-letter id of a spawn point in the game data. The same hash can appear in several playfields.
- **monsterdata**: the body record id (stat 359). `monsterdata.tsv` names each one as the game client does.
- **levels**: comma-separated levels seen. `playfields` is a comma-separated list.
- **stat**: the game's stat number, e.g. 360 = scale.
- **x z**: map coordinates in the playfield, in metres.

## Source column

- `capture`: seen in network data from the official game servers.
- `game client`: read from the game client's own data files.
- `documented`: taken from published player documentation.

Rows tagged `capture` beat the others where they disagree. Nothing here was guessed: when a value is unknown, the cell is empty.
