# Combo System

A combo is two or more characters using skills together. **Keep it simple.**

## Types

| Type | Characters | Can break the 9999 cap | Hits |
|---|---|---|---|
| **Combo** | 2 from your team | yes | one |
| **Ultimate** | 3 from your team | yes | several |
| **Cross combo** (paid) | 2, at least one from your team | yes | one |
| **Cross ultimate** (paid) | 3, at least one from your team | yes | several |

## Rules

**Combos and ultimates**
- Every character involved needs a full gauge, which is used up.
- Each character pays the MP cost of the skill they contribute.
- There's no random chance.

**Cross combos and cross ultimates**
- Only paid players can start one. They can borrow anyone's character, including a free player's.
- Only your own characters need full gauges and pay MP.
- The borrowed character pays nothing, and their gauge doesn't change. No permission is needed.
- If the borrowed character is mid-action, the cross combo waits in a queue until they finish.
- If they're knocked out or leave first, it's canceled and nothing is spent **(proposed)**.
- There's no cooldown or limit. That's the paid benefit.
- The borrowed character's part is one short action, so they aren't locked in a long animation. Normal combos and ultimates can have longer sequences.

## What Decides the Combo

Combos are a **fixed set**, the same in every world. They're chosen by the tags on the skills used:

- **Element combos**, such as fire + water
- **Weapon combos**, such as blade + bow

Order doesn't matter. The same tag can be used twice.

### How Many There Are

With 6 elements (fire, water, wind, earth, light, dark) and 6 weapons (blade, spear, staff, bow, hammer, fist):

| | Combos (pairs) | Ultimates (threes) | Total |
|---|---|---|---|
| Elements | 21 | 56 | 77 |
| Weapons | 21 | 56 | 77 |
| **Total** | **42** | **112** | **154** |

154 unique animations is a lot. Two ways to cut the work:

1. **Build from parts.** Make 6 weapon motions and 6 element effects, then layer them. Most combos then need only a name and an effect.
2. **Fewer ultimates.** Launch with only the matching ones (fire × 3, blade × 3): 12 instead of 112. That makes 54 in total.

I recommend both.

## Learning Combos

- **From items**, or
- **By seeing one used.** You must be in the battle when another player uses it, and have the right class.

The full list will live in [`../procedural/combos.md`](../procedural/combos.md).
