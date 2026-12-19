# AO World Data

Facts about the NPCs of the game Anarchy Online: which spawn point is which NPC, what body it wears, its levels, size, speed, stats, weapons, where named NPCs stand, and what they drop.

Released into the public domain (Unlicense, see LICENSE). Use it for anything; no credit needed.

## Files

All files are UTF-8, tab-separated, with one header line.

| File | Rows | What it holds |
|---|---|---|
| data/spawn-names.tsv | 3320 | Spawn hash (per playfield) to NPC name, body (MonsterData) and levels. |
| data/spawn-groups.tsv | 805 | Spawn points named from Live sightings or guides (documented, 0 sightings); `database` and `inferred` = not seen on this map; several names = the point spawns a group, weighted by sightings. |
| data/mission-npcs.tsv | 27 | NPCs seen inside missions, by mission type (Master of Silence and Master of Nanovoid = Alien Mothership bosses). |
| data/spawn-bodies.tsv | 1332 | Body (MonsterData) seen for a spawn hash; `inferred` = not seen at that spawn point: deduced from an NPC of the same name, or from identical mob pictures (0 sightings). |
| data/npcs.tsv | 2588 | Every NPC name seen: bodies (MonsterData), levels and playfields. |
| data/npc-size-speed.tsv | 6877 | Scale (percent) and run speed by name and level. |
| data/npc-stats.tsv | 6751 | Other stats by name (stat number = AO stat id). |
| data/npc-health.tsv | 745 | Health by name and level. |
| data/npc-credits.tsv | 181 | Credits on corpses. |
| data/npc-weapons.tsv | 112 | Weapon items NPCs attacked with, by name. |
| data/spawn-weapons.tsv | 491 | Weapons per spawn hash. |
| data/weapon-pools.tsv | 233 | Weapon loadouts per spawn hash seen on Live: single, pool (one drawn per spawn, weighted by sightings) or dual (both hands). |
| data/npc-looks.tsv | 1515 | Clothes (textures), meshes (incl. the item in hand: mesh = the item's stat 209) and head (stat:64) per spawn hash, from Live sightings; most common look where it varies. |
| data/npc-clothes.tsv | 580 | Second clothes list of an NPC (named texture overrides), from Live sightings. Many NPCs have all their clothes only here. See "Clothes" below. |
| data/npc-weapons-seen.tsv | 1785 | Weapons in hand and natural attacks seen on Live, per playfield and name. |
| data/missing-spawns.tsv | 1707 | Stock spawn points with no name yet (region, playfield, hash, x, z, levels, hint: dyna-camp boss family from the AO-Universe dyna-camp guide). Summary in MISSING.md. |
| data/named-spots.tsv | 93 | Spots of named NPCs. |
| data/named-bosses.tsv | 100 | Named / dyna bosses: names ('/'-separated), coords ('x z' pairs), level, respawn. |
| data/dyna-boss-names.tsv | 10 | Dyna-camp boss names seen on Live per family. The camp keeps its boss, but its name changes at each spawn. These are not the full name lists. |
| data/map-pins.tsv | 701 | Map pins (dynas, bosses, NPCs). |
| data/drops.tsv | 291 | Loot by mob. |
| data/documented-stats.tsv | 41 | Documented boss values. |
| data/passive-families.tsv | 21 | Families that do not aggro, up to a level. |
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
- **empty hash** (`spawn-bodies.tsv`, `npc-looks.tsv`, `weapon-pools.tsv`): the NPC is known by name, but no single stock spawn code is known for it. Where exactly one stock code has that name on the same map (`npc-looks.tsv`: on any map), that code is filled in. In `npc-looks.tsv` the look was seen on an NPC of that name; the spawn code can be linked by name only. `spawn-weapons.tsv` and `template-looks.tsv` still have some codes that are not in the game client's spawn records.
- **levels**: comma-separated levels seen. `playfields` is a comma-separated list.
- **stat**: the game's stat number, e.g. 360 = scale.
- **x z**: map coordinates in the playfield, in metres.

## Clothes

An NPC's clothes come in two lists. `npc-looks.tsv` has the first one (five body places, `place:texture`). `npc-clothes.tsv` has the second one, where each texture replaces a named material of the 3D model. An NPC whose first list is all zero is not undressed: look in the second list. Up to 2026-12-15 this data set had only the first list.

- **texture_overrides**: `material name:texture id`, joined with `|`.
- **unknowns**: two more numbers sent with each entry, in the same order. Their meaning is not known.
- Several rows for one NPC and playfield = different sets were seen.

## Weapons

`npc-weapons-seen.tsv` has one row for each set that an NPC carried:

- **kind** `hand`: `low item id,high item id@body place`; several weapons carried together are joined with `+`.
- **kind** `natural`: the attacks of a monster, `tag:low item id,high item id`, joined with `+` in the order sent.
- **instances**: how many NPCs were seen with that set.

It is the most complete weapon table here, and it comes straight from the captures. Where `spawn-weapons.tsv` differs, trust this one.

## Source column

- `capture`: seen in network data from the official game servers.
- `game client`: read from the game client's own data files.
- `documented`: taken from published player documentation.
- `database`: the name comes from another mob database, matched by spawn code or by spawn position. Not seen by this project. Up to 2026-12-15 these rows were wrongly labelled `documented`, or `capture` / `game client` when only the body came from there.
- `inferred`: not seen on that map or at that spawn point. Deduced from the same spawn code on another map, from a guide that fits only one code there, or as described below. Least certain.
  - In `spawn-bodies.tsv`, `inferred` bodies with sightings come from the name: an NPC of that name was seen on Live with this body, but not at this spawn point, sometimes only on another map. The sightings are those of the name. Up to 2026-12-15 these rows were wrongly labelled `capture`.
  - In `spawn-bodies.tsv`, `inferred` bodies with 0 sightings come from mob pictures: the mob's picture is identical to the picture of at least two mobs seen on Live, and all of those have this one body. In a test on mobs with known bodies, 187 of 197 (95%) got the exact body, so expect about 1 in 20 to be wrong. The 3D model was right in 195 of 197.

Rows tagged `capture` beat the others where they disagree. When a value is unknown, the cell is empty.
