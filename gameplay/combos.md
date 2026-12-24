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
- Skills with no element use the weapon animation with a plain effect **(proposed)**.
- The set is fixed, the same in every world.

### Animations

With 6 weapons (blade, spear, staff, bow, hammer, fist) and 6 elements (fire, water, wind, earth, light, dark):

| Make | Amount |
|---|---|
| Weapon motions, one for combos and one for ultimates | 12 |
| Element visuals, one small and one large | 12 |
| **Total pieces** | **24** |

Each character plays their own weapon's motion, and the element visuals are layered on top. Those 24 pieces cover 666 different combos and 8,436 ultimates.

### Effects

What a combo does depends only on its elements: 21 pairs and 56 threes, so **77 effects** to design. We can launch with the 21 pairs and the 6 matching ultimates (fire × 3 and so on), and add the rest later.

## Learning Combos

Players learn the element mix, such as fire + water, and can then use it with any weapon **(proposed)**. They learn it:

- **From items**, or
- **By seeing one used.** You must be in the battle when another player uses it, and have the right class.

The full list will live in [`../procedural/combos.md`](../procedural/combos.md).
