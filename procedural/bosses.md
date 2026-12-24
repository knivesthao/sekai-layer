# Bosses

## Ranks

| Rank | Per world | Notes |
|---|---|---|
| **Lieutenant** | the rest of the 10 to 15 | defeat a general's lieutenants to reveal that general |
| **General** | 2 to 4 | defeat all of them to reveal the overlord |
| **Overlord** | 1 | the final boss |
| **Superboss** | 1 to 3 | optional |
| **World-shatterer** | placed at random | the same set of bosses across all worlds, based on popular myths. List TBD |

Lieutenants, generals and overlords total **10 to 15** per world. For example, 3 generals with 3 lieutenants each, plus an overlord, makes 13.

Story bosses come from the world's [theme](themes.md). NPCs and party members can also become bosses ([lore](lore.md#betrayal)).

## Fight Types

| Type | Core idea |
|---|---|
| Brute | big hits, big openings |
| Duelist | fast, punishes mistakes |
| Summoner | calls in more enemies |
| Puzzle | solve something to make it vulnerable |
| Siege | the arena is the weapon |
| Fallen friend | someone you knew |
| Hunt | a chase across several places |

## Format

```yaml
boss:
  name: "The Drowned King"
  rank: general
  type: puzzle
  theme: river_of_serpents
  element: water
  weak_to: earth
  phases:
    - {hp: "100-60%", attacks: [tide_sweep, summon_drowned]}
    - {hp: "60-30%",  attacks: [crown_beam, flood]}
    - {hp: "30-0%",   attacks: [desperate_surge]}
  mechanic: "Light damage breaks the crown, which blocks all other damage"
  drops: [river_king_scale]
  story: "Reveals the truth of the broken oath"
```

## Phases

2 to 4 per boss. Each should **change the rules**, not only the numbers: new attacks, a changed arena, a new ally, or a different weakness. Signal each change clearly.

## Attacks

```yaml
attack:
  id: tide_sweep
  warning: "Waves rise behind the king"
  windup: 3.0
  targets: all              # one | a number | all
  counter: "Defend, shield, or interrupt"
  interruptible: true
```

- Dangerous attacks need a visible wind-up of at least 2.5 seconds, because players choose actions in real time.
- Leave gaps where the boss can't act, so players can set up combos.
- Position never matters ([combat](../gameplay/combat.md#targeting)).
- Stun and Slow get weaker with each use on the same boss.

## Scaling

- Bosses scale to the **world owner's level**, within the world's tier.
- Stats lock when the battle starts. They don't rise when others join, and there's no player limit.
- Every fight must be beatable by one team of 3.
- Bosses in abandoned worlds grow stronger ([multiplayer](../gameplay/multiplayer.md#abandoned-worlds)).

HP values are in [monsters.md](monsters.md#hp-by-level).

## Rewards

Always crafting materials, story progress and a piece of lore. Bosses don't return until the world is reset.

## Checklist

- [ ] The first phase teaches the mechanic
- [ ] Every attack can be read and countered
- [ ] There's a story reason for the fight
- [ ] The reward matters
