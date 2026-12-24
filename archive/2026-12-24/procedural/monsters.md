# Monster Generation

Monsters come from **ecology first**: a creature must make sense in its habitat. Then we add mutations and variants.

[update]there are monster tiers such as regular and elite[/update]

## Pipeline

1. Choose **habitat** (biome + features).
2. Build an **ecosystem**: producers, prey, predators, apex.
3. For each niche, generate a **species** from a body plan.
4. Add **behaviors**, **abilities** and **weaknesses**.
5. Roll **variants** (elite, young, corrupted) per danger level.
6. Create **drops** and **lore hooks**.

## Ecosystem

```yaml
ecosystem:
  region: r07
  niches:
    scavenger: 2 species
    ambusher: 1
    herd: 1
    pack_hunter: 1
    apex: 1          # often seeds a boss
```

Species counts: 3 to 5 normal, 1 apex, 0 to 2 anomalies (`undead`, `aberration`, `construct`) when lore calls for it.

## Body Plans

| Plan | Notes |
|---|---|
| Quadruped | wolves, boars, drakes |
| Biped | ogres, lizardfolk |
| Serpentine | snakes, eels, wyrms |
| Avian | harpies, rocs |
| Swarm | insects, bats, spirits |
| Amorphous | slimes, mold, fog |
| Colossal | single huge limbs or tree-sized |

Combine **plan + trait modifiers** (armored, venomous, spectral, camouflaged) from biome tags.

## Species Schema

```yaml
monster:
  id: m055
  name: "Peat Lurker"
  plan: amorphous
  habitat: [marsh]
  size: medium
  tier: 1
  role: ambusher
  stats: {hp: 40, attack: 8, defense: 3, speed: 2}
  abilities:
    - {id: sink_grip, effect: "Roots target in place for 2 turns"}
  behavior: "Waits submerged, flees at 25% hp"
  weaknesses: [fire, salt]
  resists: [poison]
  drops: [peat_core (common), marsh_ichor (rare)]
  tags: [wet, fungal]
```

## Stats by Tier

| Tier | HP | Attack | Abilities |
|---|---|---|---|
| 0 | 10 to 25 | 2 to 5 | 0 to 1 |
| 1 | 25 to 60 | 5 to 10 | 1 |
| 2 | 60 to 150 | 10 to 20 | 1 to 2 |
| 3 | 150 to 400 | 20 to 40 | 2 to 3 |
| 4 | 400+ | 40+ | 3+ (boss-like) |

Scale with `danger`. Same species can appear at different tiers via variants.

## Abilities

Pull from a palette (`bite`, `poison`, `web`, `charge`, `howl`, `regenerate`, `drain`, `summon`, `burrow`, `explode on death`). Ensure at least one **counterable** ability, so players can learn the monster.

## Weakness Rule

Every monster has at least one weakness and one counter-strategy that is readable from its **look and behavior** (fire weakness: dry bark skin).

## Variants

- **Elite**: +50% stats, one extra ability
- **Young/Juvenile**: weaker, travels in groups
- **Corrupted**: lore-linked mutation (`void-touched`, `plague-ridden`, `gilded`)
- **Alpha**: leads a pack, buffs allies

## Naming

`{modifier} {noun}` from habitat vocab: "Peat Lurker", "Glass Stalker", "Ashen Hound". Cultures may have local names; store both.

## Behavior Types

`territorial | nomadic | hive | solitary | pack | parasitic`. Behavior controls spawn rules (patrol, nest, ambush) and encounter size.

## Lore Hooks

20% of species get one: "Once a village pet", "Created by the Sun Court's experiments", "Worshiped as a minor spirit". These tie into [lore.md](lore.md) and become scenario fuel.

## Encounter Groups

Touching a monster on the map starts a battle with its **encounter group**, not a single creature ([`../gameplay/combat.md`](../gameplay/combat.md)). Generate groups from the ecosystem.

```yaml
encounter:
  id: e0314
  habitat: marsh
  tier: 1
  formation:
    front: [peat_lurker, peat_lurker]
    back:  [bog_witch]
  aggro_range: 4
  join_radius: 6          # nearby groups of the same faction pull in
  tags: [wet, fungal]
```

Rules:
- Groups have **roles** (front, back, support), so formations reward area attacks.
- Mix species that coexist in the ecosystem (predator with scavengers, summoner with minions).
- Cap group size at 5, with fewer for tier 3+ monsters.
- **Weaknesses overlap** at least partly, so the combo system can hit multiple enemies.
- A group's **speed spread** matters for active-time battles. Avoid groups where everything is fast, or everything is slow.

## ATB Stats

`speed` fills the gauge. Define it explicitly per monster.

| Role | Speed | Notes |
|---|---|---|
| Ambusher | high | acts often, light hits |
| Brute | low | acts rarely, heavy hits |
| Support | mid | heals, buffs, summons |

Abilities carry a **wind-up** (time before the effect) so players can react. Heavier abilities have longer, readable wind-ups. See [bosses.md](bosses.md#attack-patterns).

## Scaling for Joiners

Other players can join a battle in progress. Scale when participants change, not only at battle start:

`hp_mult = 1 + 0.6 × (participants - 1)`  (starting point; participants count players, not characters)

- Scaling adds **current and max HP** proportionally, so a joiner doesn't instantly kill a nearly-dead monster.
- Optionally add one **extra enemy** (a minion) at 3 or more participants.
- Rewards stay per player, see [items.md](items.md#loot-tables).

## Map Placement

A placement pass runs after maps are generated ([world.md](world.md#map-types)). It uses the monster's `behavior` to decide how it appears on the map.

| Map | Placement |
|---|---|
| World map | encounters spread by biome and danger, with patrols on routes and roamers in open areas. Settlements are safe. Keep a minimum distance between groups. |
| Dungeon | groups per room by room type, with guards before treasure and rooms with no monsters for puzzles. The boss room is last. |
| Location | none by default (`safe: true`), or an infestation scenario places groups. |

Placement rules:
- **Density** = f(danger, map size), capped so the player can see at least one route that avoids a fight.
- **Monster behavior** maps to movement: stationary (guard), patrol (route), roaming (area), hunting (chases on sight), ambusher (hidden).
- **Visible to all players** in the world. A group in battle is **locked** and shown as engaged.
- **Respawn rule** per map: timed, on map reload, or never (cleared by a world event). Store the rule with the placement.

```yaml
placement:
  map: r07/world
  encounter: e0314
  pos: [34, 18]
  behavior: patrol
  route: [[34,18],[40,18],[40,25]]
  respawn: {type: timed, minutes: 20}
```
