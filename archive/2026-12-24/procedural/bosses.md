# Boss Generation

Bosses are **authored structures with generated content**. Random stat piles are not enough: a boss needs a story, a readable pattern and a payoff.

[update]each world has 1-3 optional superbosses, we will also have a class of world shattering bosses that have the power to cross into different worlds, meaning they are set and can exist on many different worlds [/update]

## Pipeline

1. Pick **archetype** (what kind of fight).
2. Choose **source**: an apex monster, a lore figure, or a corrupted NPC.
3. Build **phases** (2 to 4).
4. Generate **attack patterns** and **telegraphs**.
5. Add a **mechanic** unique to the fight.
6. Define **arena** and **hazards**.
7. Set **rewards** and **narrative payoff**.

## Archetypes

| Archetype | Core idea |
|---|---|
| Brute | big hits, big openings |
| Duelist | fast, punishes mistakes |
| Summoner | adds, kill or ignore |
| Puzzle | solve a mechanic to expose it |
| Siege | arena is the weapon |
| Corrupted hero | fought as an NPC who had a story |
| Hunt | chase across multiple zones |

## Schema

```yaml
boss:
  id: b003
  name: "Ruskel the Drowned King"
  archetype: puzzle
  source: {type: lore_figure, ref: sun_court_king}
  region: r07
  tier: 3
  tags: [wet, undead, tahl]
  arena: sunken_throne_room
  phases:
    - {n: 1, hp: "100-60%", pattern: [tide_sweep, summon_drowned]}
    - {n: 2, hp: "60-30%",  pattern: [crown_beam, flood], trigger: "arena floods"}
    - {n: 3, hp: "30-0%",   pattern: [desperate_surge], enrage: true}
  mechanic: "Crown must be shattered with reflected light before damage lands"
  weaknesses: [radiant, sound]
  rewards:
    guaranteed: [item: tier_3_with_origin_sun_court]
    unlocks: [region_r08_gate]
  narrative_payoff: "Reveals truth of the queen's bargain ([lore](lore.md))"
```

## Phases

Each phase should **change the rules**, not only the numbers.

- New attack set
- Arena change (flood, collapse, darkness)
- New ally or hazard
- Different weakness exposed

Phase transitions need a clear **tell** (sound, animation, dialogue line).

## Attack Patterns

Each attack:

```yaml
attack:
  id: tide_sweep
  telegraph: "Waves rise on the left side"   # visible cue
  windup: 3.0              # ATB seconds before it lands; shown as a cast bar
  effect: "Wide arc, hits the front row"
  counter: "Move the party, defend, or interrupt"
  interruptible: true      # stun or heavy hit during wind-up cancels it
  gauge_cost: 1.0          # how long the boss waits before acting again
```

The game uses **active-time battles** ([`../gameplay/combat.md`](../gameplay/combat.md)), so telegraphs are wind-ups and gauges, not "your move" turns.

Rules:
- **Wind-up must be readable at menu speed.** In multiplayer there's no wait mode, so players pick actions in real time. Use a minimum of ~2.5 seconds for lethal attacks.
- Avoid chaining unavoidable attacks, and escalate through **combination** and wind-up overlap rather than only damage.
- Give each phase **gaps** where the boss's gauge is empty, so a team can burst or combo.
- Interrupts and `stun` get **diminishing returns** against bosses ([combos.md](combos.md#balance-constraints)).
- Big attacks should **target shapes** (row, circle, all) that make positioning and team choice matter.

## Mechanics Library

`shield_break | weak_point | environmental_trigger | cleanse_debuff | split_attention | timed_cycle | ally_assist | transformation`

Pick one mechanic and build the encounter around it. Add a second only for tier 4.

## Arenas

Roll by region tags + features. Include **hazards** (lava, flood, collapsing floor), **cover**, **interactive objects** (pillars, bells, levers) and **entry/retreat points**.

## Difficulty Scaling

Bosses can be joined mid-fight by other players, so scale with **participants** (players, each with a team of 3):

`hp = base_hp × tier_mult × (1 + 0.6 × (participants - 1))`

- Recompute when someone joins or leaves, preserving the HP percentage.
- Phase thresholds use percentages, so scaling doesn't break them.
- At 3 or more participants, add an **extra phase element** (an added minion wave or a second target) so more people have something to do.
- Mechanics that need a specific role (reflect the light, hold a switch) must work with one player's team of 3 **and** be shareable among many.
- Optional **hard mode** adds one modifier (`shorter wind-ups`, `extra phase`).
- Rewards are **per participant** ([items.md](items.md#loot-tables)), with a contribution threshold to avoid free loot.

## Placement

- One **regional boss** per 3 to 5 regions, tied to an apex species or faction leader.
- One **world boss** per major conflict from [lore.md](lore.md).
- Optional **secret bosses** gated on discovery (hidden key, rare item).

## Rewards

Always: a **unique drop**, **progress unlock**, **lore reveal**. Sometimes: a companion, a faction shift, a permanent world change.

## Quality Checklist

- [ ] Fight teaches its mechanic in phase 1
- [ ] Every attack is readable and counterable
- [ ] Story reason exists for the fight
- [ ] Reward matters, narratively and mechanically
