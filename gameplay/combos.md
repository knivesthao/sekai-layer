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

Every skill has a **weapon** and an **element**. Both count, so they never compete:

- **Weapons decide the animation.** A blade user slashes, a bow user shoots.
- **Elements decide the effect**, both how it looks and what it does.

For example, a fire blade skill plus a water bow skill is a slash and a shot that burst into steam. The steam is what slows the enemies.

- Order doesn't matter, and the same weapon or element can be used twice.
- Skills with no element use the weapon animation with a plain effect.
- The set is fixed, the same in every world.

### Animations

With 6 weapons (blade, spear, staff, bow, hammer, fist) and 6 elements (fire, water, wind, earth, light, dark):

| Make | Amount |
|---|---|
| Weapon motions, one for combos and one for ultimates | 12 |
| Element visuals, one small and one large, recolored for each element | 2 |
| **Total pieces** | **14** |

Each character plays their own weapon's motion. The element visuals are background animations, and only their color changes. Those 14 pieces cover 666 different combos and 8,436 ultimates.

### Effects

What a combo does depends only on its elements: 21 pairs and 56 threes, so **77 effects** to design. We can launch with the 21 pairs and the 6 matching ultimates (fire × 3 and so on), and add the rest later.

## Learning Skills

Players learn **skills**, not combos: Firesword, Firesword Strike, Fireball and so on. Any skills they know can be combined into a combo or an ultimate, with nothing extra to learn.

How players get new skills is undecided, see K10 in [open questions](../open-questions.md#later).

The full list of combo effects will live in [`../procedural/combos.md`](../procedural/combos.md).
