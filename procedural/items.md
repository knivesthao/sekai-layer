# Items

A loot system similar to *Diablo*: monsters drop gear in four tiers with random bonuses.

## Tiers

| Tier | Bonuses | Needs identifying | Source |
|---|---|---|---|
| Normal | none | no | drops, shops |
| Magic | 1 to 2 | no | drops, shops |
| Rare | 3 to 4 | yes | drops |
| Legendary | fixed power, plus 3 to 4 | yes, if dropped | crafted, and some also drop |

The number of bonuses is **(proposed)**.

## Gear Slots

| Slot | Types |
|---|---|
| Weapon | blade, spear, staff, bow, hammer, fist |
| Armor | light, heavy |
| Helmet | light, heavy |
| Gloves | |
| Shoulders | |
| Right ring, left ring | |
| Amulet | |
| Shoes | |

No dual wielding and no shields. Gear stays with the party slot ([party members](../gameplay/party-members.md#gear)).

## Other Items

| Type | Rule |
|---|---|
| Consumable | used up, in or out of battle |
| Permanent | used like a consumable but never runs out. Has a cooldown |
| Material | dropped by monsters, used for crafting |
| Key item | needed for quests |

## Identifying Items

Rare and legendary stats **aren't decided until the item is identified**. Players can use:

- an NPC, or
- the **Heaven's Looking Glass**, an item for paid players that works anywhere

## Legendary Items

- Each has a **fixed power**, with numbers rolled inside a set range, as in *Diablo 3* and *4*.
- There are two tiers:

| Legendary tier | Can be crafted | Can drop |
|---|---|---|
| Droppable | yes | yes |
| Craft-only | yes | never |

- Crafting uses materials that monsters and bosses drop. The strongest legendaries are unique to each class.
- They're a fixed set, not generated.
- Crafted legendaries roll their numbers when crafted **(proposed)**.

```yaml
legendary:
  name: "Oath of the River King"
  class: TBD
  slot: weapon
  source: craft_only                    # craft_only | droppable
  power: "Combos restore {5-10}% MP"    # fixed effect, rolled number
  materials: [river_king_scale, oathstone x3]
```

## Bonuses

Bonuses come from a fixed list and are named by prefix and suffix:

- **Prefix:** Searing (fire damage), Frostbitten (water damage), Keen (critical hits), Warding (defense)
- **Suffix:** of the Fox (speed), of Embers (fire resistance), of Fortune (luck)

Higher tier worlds roll higher numbers.

## Drops

- Every player gets their own drops. Nothing is shared, and there's no minimum contribution.
- Chance depends on the **monster** and the **highest luck in the player's own team of 3**.
- Battles with more than one player have better drop rates.
- Bosses in abandoned worlds have much better drops ([multiplayer](../gameplay/multiplayer.md#abandoned-worlds)).

### Highest Drop Chance

1. Start with the monster's chance to drop the item, then apply luck and other bonuses.
2. **Free players:** the result can't go above the limit below.
3. **Paid players:** add **25 points**, with no limit.

| Tier | Free players' limit | Paid players' limit |
|---|---|---|
| Rare | 50% | none, up to 100% |
| Legendary (droppable) | 25% | none, up to 100% |

| Example, after luck and bonuses | Free | Paid |
|---|---|---|
| Legendary at 1% | 1% | 26% |
| Legendary at 40% | 25% | 65% |
| Rare at 80% | 50% | 100% |

- This always depends on the player, not the place. The limits apply everywhere, including [abandoned worlds](../gameplay/multiplayer.md#abandoned-worlds).
- The 25 points only apply to items that monster can already drop. Craft-only legendaries still never drop.
- **Only elites and bosses can drop legendaries (proposed).** Paid players get at least a 25% chance at each one, so regular monsters would hand them out constantly.
