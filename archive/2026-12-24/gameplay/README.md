# Gameplay

This folder defines **how the game plays**: what the player does moment to moment, how they progress, and what makes it fun. The generators in [`../procedural/`](../procedural/README.md) build content to suit these decisions.

> Status: direction set. A turn-based multiplayer JRPG in the style of *Chrono Trigger*. Details are still being defined. [update]with class system similar to Bravely Default, and the loot system similar to Diablo.[/update]

## Vision

- *Chrono Trigger*-style **active-time battles** (gauges fill by speed) that start from visible monsters on the map (no random encounters). Wait mode only when the player is alone in the world.
- Teams of 3: a main character plus up to 2 hired mercenaries
- Player-owned worlds that others can visit, plus a shared lounge for players who have conquered their first world
- Monsters on the world map, in dungeons and in locations
- Multiplayer: other players can join a battle in progress
- Combo system: combine attacks across characters, including other players' characters

## Files

| File | Covers | State |
|---|---|---|
| [genre.md](genre.md) | vision, decisions, open questions | drafted |
| [combat.md](combat.md) | battle start, ATB model, actions, scaling | ATB decided, formulas TBD |
| [combos.md](combos.md) | combo types, definition, multiplayer rules | trigger decided (2+ full gauges), rest to be simplified |
| [party-members.md](party-members.md) | classes, recruiting, ownership, loyalty, death | proposed, needs confirmation |
| [exploration.md](exploration.md) | world map, dungeons, locations, monster placement | drafted |
| [multiplayer.md](multiplayer.md) | teams, mercenaries, world model, joining, sync, loot | teams and world model decided, rest TBD |

## Next Up

- [ ] **Confirm mercenary rules** in [party-members.md](party-members.md) (currently proposed)
- [ ] **Tackle the combo system.** It should be simple: no percentage chance, and a combo can be activated whenever two or more characters have their ATB gauge filled. Simplify [combos.md](combos.md) and [`../procedural/combos.md`](../procedural/combos.md) to match.

## Still To Define

| Topic | Questions | Suggested file |
|---|---|---|
| Core loop | What does the player do every few minutes, every hour, every session? | `core-loop.md` |
| Progression | Levels, gear, skills, techs, unlocks? | `progression.md` |
| Death and failure | Respawn, penalties, party wipe, saves? | `failure.md` |
| Social systems | Dialogue, reputation, factions, companions? | `social.md` |
| Economy and crafting | Currency, shops, materials, crafting depth? | `economy.md` |
| Story structure | Linear plot, or generated arcs only? | `story.md` |

## Why It Matters to Procedural Generation

| Gameplay decision | Affects |
|---|---|
| Combat style | monster stats and abilities, boss phases and telegraphs |
| Progression model | item tiers, loot tables, danger curve |
| Death and failure | scenario difficulty, checkpoints, dungeon layout |
| Exploration model | region count and size, connections, fast-travel rules |
| Social depth | NPC relationship graphs, dialogue topic slots, faction systems |
| Session length | scenario pacing, world scale |

## Conventions

- One topic per file, kept short.
- Record decisions with a one-line **why**.
- Mark undecided items `TBD` rather than guessing.
