# Monster Generation

Monsters come from **ecology first**: a creature must make sense in its habitat. Then we add mutations and variants.

Monsters come from the prepared bank for the world's [theme](themes.md). The steps below are for filling that bank.

There are two ranks: **regular** and **elite**. Only elites (and [bosses](bosses.md)) scale, to the world owner's level.

## Pipeline

1. Choose **habitat** (biome + features).
2. Build an **ecosystem**: producers, prey, predators, apex.
3. For each niche, generate a **species** from a body plan.
4. Add **behaviors**, **abilities** and **weaknesses**.
5. Add **variants** (elite, young, corrupted).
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
  rank: regular
  level: 12
  role: ambusher
  stats: {strength: 24, vitality: 18, magic: 10, spirit: 14, speed: 40, luck: 10}
  abilities:
    - {id: sink_grip, effect: "Slows one target"}
  behavior: "Waits submerged, flees at 25% hp"
  element: water
  weak_to: earth
  drops: [peat_core (common), marsh_ichor (rare)]
  tags: [wet, fungal]
```

## HP by Level

**(proposed)** Based on how many basic hits it takes an equal-level character to win: 5 for regular, 25 for elite, 80 for a lieutenant, 150 for a general and 300 for an overlord. Players have three characters and stronger skills, so real fights are shorter.

| Level | Regular | Elite | Lieutenant | General | Overlord |
|---|---|---|---|---|---|
| 1 | 110 | 540 | 1,700 | 3,200 | 6,500 |
| 20 | 650 | 3,300 | 10,000 | 20,000 | 39,000 |
| 40 | 1,600 | 7,800 | 25,000 | 47,000 | 94,000 |
| 60 | 2,700 | 14,000 | 43,000 | 81,000 | 160,000 |
| 80 | 4,000 | 20,000 | 65,000 | 120,000 | 240,000 |
| 95 | 5,100 | 26,000 | 82,000 | 150,000 | 310,000 |
| 100 | 5,500 | 27,000 | 88,000 | 160,000 | 330,000 |

Monster levels stay within the [world's tier](../gameplay/multiplayer.md#world-tiers).

## Abilities

Pull from a palette (`bite`, `poison`, `web`, `charge`, `howl`, `regenerate`, `drain`, `summon`, `burrow`, `explode on death`). Ensure at least one **counterable** ability, so players can learn the monster.

## Weakness Rule

Every monster has at least one weakness and one counter-strategy that is readable from its **look and behavior** (fire weakness: dry bark skin).

## Variants

- **Elite**: more HP, one extra ability, better drops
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
  monsters: [peat_lurker, peat_lurker, bog_witch]
  aggro_range: 4
  join_radius: 6          # nearby groups of the same faction pull in
  tags: [wet, fungal]
```

Rules:
- Mix **roles** (attacker, support, summoner), so players have a reason to choose targets.
- Mix species that coexist in the ecosystem (predator with scavengers, summoner with minions).
- Cap group size at 5. Monsters may summon more during battle.
- **Weaknesses overlap** at least partly, so the combo system can hit multiple enemies.
- A group's **speed spread** matters for active-time battles. Avoid groups where everything is fast, or everything is slow.

## ATB Stats

`speed` fills the gauge. Define it explicitly per monster.

| Role | Speed | Notes |
|---|---|---|
| Ambusher | high | acts often, light hits |
| Brute | low | acts rarely, heavy hits |
| Support | mid | heals, buffs, summons |

Abilities carry a **wind-up** (time before the effect) so players can react. Heavier abilities have longer, readable wind-ups. See [bosses.md](bosses.md#attacks).

## Scaling

- Stats lock when the battle starts and don't rise when players join.
- Regular monsters have fixed levels. Elites scale to the world owner's level.
- See [combat](../gameplay/combat.md#multiplayer-battles) for how joining works.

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
- **Respawn** is on a timer ([exploration](../gameplay/exploration.md#respawn)).

```yaml
placement:
  map: r07/world
  encounter: e0314
  pos: [34, 18]
  behavior: patrol
  route: [[34,18],[40,18],[40,25]]
  respawn: {type: timed, minutes: 5}
```
