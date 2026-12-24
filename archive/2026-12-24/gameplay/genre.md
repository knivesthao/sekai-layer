# Genre and Vision

## Decided

A **turn-based, multiplayer JRPG** in the style of *Chrono Trigger* [update]AND Bravely Default[/update].

- **Visible enemies, no random encounters.** Monsters exist on maps. The player chooses to engage by touching or approaching one.
- **Three map scales**, all containing monsters: world map, dungeons, and locations (towns, ruins, camps).
- **Drop-in battles.** If another player is fighting a monster, nearby players can join.
- **Combo system.** A character can combine attacks with another character, including characters controlled by other players.
- **Multiplayer is a core feature**, not an add-on.
- **Active Time Battle.** Gauges fill by speed. Wait mode exists only when the player is alone in the world.
- **Teams of 3.** The main character plus up to 2 hired mercenaries, all controlled by one player.
- **Player-owned worlds.** Each player owns a world others can visit. A shared lounge connects players who have conquered their first world. See [multiplayer.md](multiplayer.md#world-model).

## Reference: Chrono Trigger Traits We Likely Keep

| Trait | Notes |
|---|---|
| Battles start on the map, no separate load | keeps flow fast, lets players see who is nearby |
| Enemy placement matters | positioning and area attacks reward grouping |
| Single, double and triple "techs" | basis for the combo system, see [combos.md](combos.md) |
| Small active party | exact size TBD |

## Open Questions

| Question | Options |
|---|---|
| Perspective | 2D top-down / isometric 2D (CT-style), or 3D |
| Players per world | 2 to 4 co-op, up to 16, or MMO-scale |
| Player vs player | none, duels only, or arenas |
| Mercenary rules | hire cost, loyalty, death, availability |

## Impact on Procedural Generation

- **Every map type needs a monster-placement pass** in [`../procedural/monsters.md`](../procedural/monsters.md): world map, dungeon, location.
- **Monsters are encounter groups**, not single creatures: formations, positions and mixed species.
- **Multiplayer scaling:** monster HP and boss phases must scale with the number of participants who join.
- **Seeds must be shared.** All players in a world must see the same generated content.
- **Worlds have an owner and a seed.** Generation must work per world, ready for the later per-player-world model.
- **Mercenaries need an NPC generator mode** ([`../procedural/npc.md`](../procedural/npc.md)): techs, combo tags, hire cost.
