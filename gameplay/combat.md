# Combat

Active-time battles that start when a player touches a visible monster on the map.

Items marked **(proposed)** are starting values to playtest.

## Starting a Battle

1. The player touches, approaches or attacks a monster on the map.
2. Nearby monsters in the same group join in. Monsters can also summon creatures that weren't on the map.
3. The battle plays out **in place** on the map, with no scene change.
4. It ends in victory, defeat or escape. Each player gets their own drops, and monsters respawn on a timer ([exploration.md](exploration.md#respawn)).

Characters move around during battle, but **only for show**. Players can't reposition them, and position never affects who gets hit.

### Map Advantage (proposed)

| How the battle starts | Player gauges | Monster gauges |
|---|---|---|
| Normal | random, 0 to 50% | random, 0 to 50% |
| Player hits the monster from behind | full | empty |
| Monster ambushes the player | empty | 50% |

Hitting from behind also gives the player's team **Empower** and the monsters **Vulnerable** for the first 10 seconds. Together that's about 56% more damage. An ambush doesn't give monsters the same bonus.

## Turn Model

**Active Time Battle.** Each character's gauge fills at a rate set by speed. When it's full, they can act.

- **Wait mode** pauses gauges while choosing from menus. It only exists when the player is alone in the world.
- One player controls all three of their characters, so several gauges can be full at once.
- **Waiting is allowed.** A character with a full gauge can hold it for as long as the player likes, for example to line up a combo.

### Gauge Rules (proposed)

| Rule | Value |
|---|---|
| Fill time | `8 - (speed - 10) × 5 / 89` seconds: 8s at speed 10, 3s at speed 99 |
| Haste / Slow | fill time × 0.67 / × 1.5 |
| Wind-up, basic attack or item | none |
| Wind-up, skill | 0.5 to 1.5s |
| Wind-up, combo or ultimate | 1s |
| Wind-up, dangerous boss attack | at least 2.5s, with a visible warning |
| Interrupts | only Stun or a skill marked "interrupt" cancels a wind-up. The target's gauge drops to half. Normal hits never interrupt |
| Joining mid-battle | gauges start empty |

## Actions

| Action | Description |
|---|---|
| Attack | basic, no cost |
| Skill | class ability, costs MP |
| Combo / Ultimate | skills used together, see [combos.md](combos.md) |
| Item | consumable, or a permanent item with a cooldown |
| Defend | reduces damage until the next action |
| Escape | chance-based, blocked on bosses |

### Auto-Battle

Players can give each character set actions to perform automatically, based on the auto-battle in the first *Bravely Default*. There are no Brave or Default commands.

## Targeting

Skills target **one enemy**, **a set number of enemies**, or **all enemies**. A wide attack hits everyone it targets, wherever they're standing. Boss attacks work the same way against players.

## Stats

Max level is **100**. Each stat runs from **10 to 99**.

| Stat | Determines |
|---|---|
| Strength | physical damage |
| Vitality | physical defense, HP |
| Magic | magic damage, MP |
| Spirit | magic defense |
| Speed | gauge speed |
| Luck | critical hits, steal rate and drop rate |

- **Drops** use the highest luck in the player's own team of 3.
- **Limiter:** consuming an A-class item removes it. After that, only class and gear bonuses can push stats above 99.
- Classes boost different stats.

## HP, MP and Damage (proposed)

```
HP      = 50 + level × (10 + vitality × 0.9)
MP      = 20 + level × magic × 0.09
Damage  = power × attack stat × (10 + level) / 5 × 100 / (100 + defense stat)
```

- Attack stat is strength or magic. Defense stat is the target's vitality or spirit.
- `power` is 1 for a basic attack and up to about 4 for the strongest skills.
- Critical hits and elemental weaknesses each multiply damage by 1.5. Hitting a resisted element halves it.
- No single hit passes **9999**, except [combos and ultimates](combos.md).

| | Level 1, stats 10 | Level 50, stats 50 | Level 100, stats 99 |
|---|---|---|---|
| Player HP | 69 | 2,800 | 9,960 |
| Player MP | 21 | 245 | 911 |
| Basic hit on an equal target | 20 | 400 | 1,095 |

Monster HP follows from this, see [monsters.md](../procedural/monsters.md#hp-by-level).

## Elements (proposed)

Four elements in a circle, plus two opposites:

```
water → fire → wind → earth → water      (each beats the next)
light ↔ dark                             (each is weak to the other)
```

Ice counts as water. "Earth" replaces "rock" or "matter" because it covers stone, sand, metal and plants.

## Status Effects (proposed)

**Beneficial**

| Effect | What it does |
|---|---|
| Regen | gain HP over time |
| Haste | gauge fills faster |
| Shield | absorbs damage |
| Focus | next hit is critical |
| Empower | deals 25% more damage |

**Detrimental**

| Effect | What it does |
|---|---|
| Poison | lose HP over time |
| Stun | gauge stops, wind-up canceled |
| Slow | gauge fills slower |
| Silence | no skills |
| Weaken | deals 25% less damage |
| Vulnerable | takes 25% more damage |

The same effect doesn't stack with itself. Using it again restarts its timer.

Stun and Slow get weaker each time they're used on the same boss.

## Multiplayer Battles

- Monster stats **lock when the battle starts** and never go up for joiners. Outnumbering a boss is intended: it lets friends rush a player to the A and S tier worlds, where most of the fun is.
- Elites and bosses scale to the **world owner's level**.
- If a player leaves or disconnects, their team is removed. If the fight was set up for a group, it scales down.
- Everyone in the battle gets full EXP.
- Battles with more than one player have better drop rates, to reward helping: +25% **(proposed)**.

### Losing Your Whole Team

- **In your own world:** it counts as a death, even if other players are still fighting. If they win before you're ejected, you still get the EXP.
- **Paid players** can use a special item to stay in the battle, and other players can revive them.
- **As a visitor:** you're ejected and must wait before returning ([multiplayer.md](multiplayer.md#visitors)).
