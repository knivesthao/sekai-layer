# Combo List

Combos are a **fixed set**, never generated. The rules are in [`../gameplay/combos.md`](../gameplay/combos.md).

> To do: write the full list once the class list is ready.

## Skill Tags

| Kind | Tags |
|---|---|
| Element | fire, water, wind, earth, light, dark |
| Weapon | blade, spear, staff, bow, hammer, fist |

## Format

```yaml
skill:
  name: "Ember Slash"
  class: TBD
  tag: fire
  mp: 4
  windup: 0.8
  power: 1.4

combo:
  name: "Steam Burst"
  type: combo             # combo | ultimate
  tags: [fire, water]     # order doesn't matter
  effect: "Hits all enemies, applies Slow"
```

## Checks

- Every pair of tags has exactly one combo.
- Every tag belongs to at least one class.
- Every combo can be learned from an item.
