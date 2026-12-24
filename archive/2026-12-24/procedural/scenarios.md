# Scenario Generation

Scenarios are the **glue**: quests, events and dungeons built from the world, lore, NPCs, items, monsters and bosses already generated.

## Pipeline

1. Pick a **hook** from existing data (settlement problem, NPC want or secret, faction conflict, monster lore hook).
2. Choose a **scenario template**.
3. Fill **slots** with concrete entities (who, where, what, why).
4. Add a **complication** and a **choice**.
5. Define **outcomes** and **consequences**.
6. Attach **rewards** and **follow-ups**.

## Hook Sources

| Source | Example |
|---|---|
| Settlement problem | "tainted_wells" in Ashkel |
| NPC want or secret | Dahn smuggles people past the toll |
| Faction conflict | Pale Ledger vs Order of Embers |
| Monster lore hook | Peat Lurkers were once the town's guardians |
| Item history | A blade from the Sun Court resurfaces |
| Boss | Drowned King stirs |

## Templates

| Template | Structure |
|---|---|
| Fetch | Get `{item}` from `{place}` for `{npc}` |
| Escort | Take `{npc}` to `{place}` through `{danger}` |
| Hunt | Kill or capture `{monster}` threatening `{place}` |
| Investigate | Find who/what caused `{problem}` |
| Delve | Clear `{dungeon}`, retrieve `{goal}` |
| Heist | Steal `{item}` from `{faction}` |
| Defend | Hold `{place}` against `{wave}` |
| Diplomacy | Broker between `{faction_a}` and `{faction_b}` |
| Rescue | Free `{npc}` held by `{captor}` |
| Mystery | Unmask `{culprit}` using clues |

## Schema

```yaml
scenario:
  id: s0128
  template: investigate
  title: "The Taste of Ashkel's Water"
  hook: {type: settlement_problem, ref: tainted_wells}
  giver: n0098
  location: ashkel
  objectives:
    - "Test the three wells"
    - "Find the source in the peat mines"
    - "Decide what to do with the culprit"
  complication: "Council forbids digging in the old plague pit"
  twist: "The source is the pit, and the council knew"
  choices:
    - {id: expose, effects: {council: hostile, town: grateful}}
    - {id: bury, effects: {council: friendly, town: sick}}
    - {id: cleanse, requires: item_with_tag_holy, effects: {all: neutral}}
  enemies: [peat_lurker, drowned_thrall]
  boss: null
  rewards: {xp: 300, items: [tier_1_loot], reputation: {ashkel: +2}}
  follow_ups: [s0129_plague_pit_expedition]
  tags: [investigate, marsh, moral_choice]
```

## Complications and Twists

**Complication** (obstacle during play):
`time pressure | betrayal | wrong information | environment | rival party | moral dilemma`

**Twist** (reveal, ~30% of scenarios):
`ally is culprit | goal is a trap | enemy is sympathetic | item is cursed | quest giver lied | the real problem is elsewhere`

Twist must be **foreshadowed** with at least one clue earlier in the scenario.

## Dungeons

```yaml
dungeon:
  theme: sunken_temple
  rooms: 8..14
  layout: [entrance, branching_hall, puzzle, treasure, mini_boss, shortcut, boss]
  hazards: [flooding, traps]
  enemies: from ecosystem + lore (undead of the court)
  loot: rooms get weighted tables by tier
  story_fragments: 3     # lore pieces to discover
```

Generate as a **graph** first (rooms and links with locks/keys), then lay out spatially. Ensure at least one loop and one shortcut. Place the boss farthest from the entrance by path length.

## Random Events

Short encounters during travel. Roll by region and time.

`ambush | traveling merchant | omen | weather | refugees | strange site | rival band | rumor`

Each has 2 to 3 options with consequences, and may escalate into a full scenario.

## Chains and Arcs

Link scenarios into **arcs** using their `follow_ups`:

1. **Setup**: small local problem
2. **Escalation**: reveals larger conflict
3. **Turn**: twist ties to lore
4. **Climax**: boss or major choice
5. **Aftermath**: world state changes

World state flags (`ashkel_cleansed`, `council_overthrown`) feed back into later generation, changing NPC attitudes, shops and region danger.

## Pacing Controller

Track the **tension curve** over time and bias template selection:

- After 2 combat-heavy scenarios, favor investigation or diplomacy.
- After a boss, offer a calm scenario.
- Keep roughly: 40% combat, 25% exploration, 20% social, 15% puzzle.

## Multiplayer

The world is shared ([`../gameplay/multiplayer.md`](../gameplay/multiplayer.md)), so scenarios must work with several players.

- **Shared state.** Scenario progress is stored as **world state** (flags), so one player's choice can change what others see. Decide per scenario whether it is `shared` (one outcome for the world) or `per_player` (each player runs it).
- **Per-player scenarios** use a personal progress flag, so latecomers can still do the quest.
- **Cooperative objectives.** Dungeons and defend scenarios support several parties. Objectives should work for one team of 3 and scale up.
- **Conflicting choices.** For shared moral choices, resolve by first completion, vote, or the party who finishes the scenario (decide per template). Show the result to others as a world event.
- **Rewards** are per participant, with a contribution threshold.
- **Escorts and NPC objectives** belong to one party at a time, or are duplicated per party.
- **World events** (an arc stage advancing) are broadcast to all players in the world.

```yaml
scenario:
  scope: shared | per_player
  max_parties: 4
  choice_resolution: first_completion | vote | finisher
```

### Visiting Another World

Once players own worlds ([README](README.md#1b-a-world-is-a-unit)), a visitor can join scenarios in the host's world. Open questions: whether visitors can alter shared state, and what rewards carry back home.

## Validation

- Every scenario is **completable** (required items and places reachable).
- No dead-end choices without consequences.
- Rewards fit tier and region danger.
- No duplicate hook within 5 scenarios.
- Completable by **one team of 3** with no other players online.
- Shared scenarios cannot dead-end the world for a player who arrives later.
