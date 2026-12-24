# Exploration and Maps

Three kinds of map, all containing visible monsters.

| Map | Scale | Content |
|---|---|---|
| **World map** | whole world, regions as areas | travel between locations, roaming monsters, overworld features |
| **Dungeon** | enclosed, multi-room | puzzles, traps, loot, bosses, dense monster groups |
| **Location** | town, village, ruin, camp | NPCs, shops, quests, sometimes monsters |

## World Map

- Built from the region grid in [`../procedural/world.md`](../procedural/world.md).
- Monsters appear by biome and danger, and may roam, patrol or guard spots.
- Locations (settlements, dungeons) are nodes the player enters.
- Travel is on foot at first. Fast travel and vehicles are TBD.

## Dungeons

- Generated as room graphs with keys, locks, loops and shortcuts ([`../procedural/scenarios.md`](../procedural/scenarios.md#dungeons)).
- Monsters are placed in rooms, and a boss sits at the far end.

## Locations

- Settlements from the world layer, with NPCs and shops.
- Monsters appear in some locations (infested ruins, besieged towns). Safe zones are defined per location.

## Monster Placement Rules

| Behavior | Map movement |
|---|---|
| Stationary | guards a spot, no movement |
| Patrol | walks a route |
| Roaming | wanders an area |
| Hunting | chases when it sees a player |
| Ambusher | hidden until approached |

Placement considerations:
- **Visible to everyone** in the world. Other players see a monster you're fighting and can join.
- **Engaged monsters are locked** to their battle. They don't also fight a third party in separate instances.
- **Respawn rules** (TBD): timed, on leaving the area, or on world events.

## Open Questions

- Do players share one map instance or each have their own with a shared state?[update]shared, but owned by a player[/update]
- Are dungeons instanced per party or shared? [update]shared[/update]
- How far can a player join a battle from (range, line of sight)?[update]range[/update]
- Do monsters on the world map scale with player level or stay fixed?[update]only elite and boss level monsters scale[/update]
