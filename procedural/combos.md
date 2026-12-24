# Combo List

Combos are a **fixed set**, never generated. The rules are in [`../gameplay/combos.md`](../gameplay/combos.md).

> To do: write the full list once the class list is ready.

## Skill Tags

Every skill has one weapon tag, and usually one element tag.

| Kind | Tags | Decides |
|---|---|---|
| Element | fire, water, wind, earth, light, dark | the effect |
| Weapon | blade, spear, staff, bow, hammer, fist | the animation |

## Format

```yaml
skill:
  name: "Ember Slash"
  class: TBD
  weapon: blade
  element: fire
  mp: 4
  windup: 0.8
  power: 1.4

combo:
  name: "Steam Burst"
  type: combo             # combo | ultimate
  elements: [fire, water] # order doesn't matter
  effect: "Hits all enemies, applies Slow"
```

## Checks

- Every pair of elements has exactly one combo.
- Every weapon has a combo motion and an ultimate motion.
- Every tag belongs to at least one class.
- Every skill can be learned by at least one class.
