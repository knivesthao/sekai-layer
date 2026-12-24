# Item Generation

Items are assembled from **base + material + affixes + history**, paid for from a power budget.

[update]Items have tiers such as in Diablo, normal, magic, rare, and legendary/unique (we'll call it legendary). Drop rates are based on monster and character's luck stat. Rare and Legendary items need to be identified. Their stats don't get determined until they are identified.[/update]

## Pipeline

1. Pick **category** and **base type**.
2. Roll **tier** (modified by source danger).
3. Pick **material** (filtered by region tags).
4. Spend **budget** on affixes (positive) and drawbacks (negative refund).
5. Roll **origin/history** from lore.
6. Build **name** and **description** from templates.

## Categories
[update]
| Category | Examples |
|---|---|
| Weapon | blade, spear, bow, staff, hammer |
| Armor | helm, cuirass, boots, shield, cloak |
| Trinket | ring, amulet, charm, token |
| Consumable | potion, scroll, food, bomb, tool |
| Material | ore, hide, herb, essence |
| Relic | quest item, key item, artifact |
Change to:


equipable:
weapon types: blade, spear, staff, bow, hammer, fist
armor types: light, heavy
helmet: light, heavy
right hand
left hand
right ring
left ring
amulet
shoes

consumeables: items that can either be used in a battle that either get consumed

permanent: like consumeables, but can be used forever

[/update]
## Schema

```yaml
item:
  id: i9021
  base: longsword
  tier: 2
  material: moonsteel
  slots: 1
  stats: {damage: 12, speed: 1.0}
  affixes:
    - {id: frostbite, type: prefix, effect: "+4 cold damage", cost: 2}
  drawbacks:
    - {id: hungering, effect: "Drains 1 hp per kill", refund: 1}
  origin: {era: golden_age, culture: tahl, event: fall_of_the_sun_court}
  name: "Frostbitten Moonsteel Longsword of the Sun Court"
  tags: [cold, tahl, relic_adjacent]
```

## Budget

`total_cost <= tier_budget` (see [README](README.md#4-rarity-and-power-budget)). Drawbacks add refund, but are capped at 50% of the budget so items never become pure upside.

## Materials

Tied to biome and danger.

| Material | Tags | Effect |
|---|---|---|
| Iron | any | baseline |
| Bone | cold, undead | light, brittle |
| Moonsteel | rare, magic | +magic damage |
| Glasswood | forest, ancient | bonus to speed |
| Voidglass | strange, epic | pierces armor, fragile |

## Affixes

Prefix = offense/style, suffix = utility/theme.

- **Prefix**: Searing, Frostbitten, Keen, Warding, Hollow, Savage
- **Suffix**: of the Fox (evasion), of Embers, of the Tide, of Quiet, of Sorrow

Rules:
- Max 1 prefix and 1 suffix at tiers 1 to 2, 2 each at tier 3+.
- No conflicting pairs (Searing + Frostbitten).
- Affix pool filtered by **item tags** and **origin culture**.

## Legendary Items (Tier 4)

Not random affix piles; they are **authored shapes** with generated fillers:

1. A **core power** that changes how play works.
2. A **cost or curse** that ties to a story.
3. A **history** linked to a real lore event, with a hidden truth.
4. An **awakening condition** (kill a boss, visit a site) that unlocks more power.

## Consumables

Define by **effect + delivery + side effect**:

`heal | buff | cure | ward | explosive | utility` × `drink | throw | eat | read` × `none | bitter taste | nausea | vision`

Unidentified potions use randomized appearance per seed; identification reveals the mapping.

## Loot Tables

Drop = `base_table(source_type) × tier_curve(danger) × tag_boosts`.

- **Personal loot.** Each participant in a battle rolls independently, to keep multiplayer fair and simple. A player must meet a minimum contribution to qualify (damage, healing, support).
- Drops count **participants**: more players do not reduce each player's chance.
- Monsters drop their own **materials** (see [monsters.md](monsters.md)).
- Chests scale with region danger.
- Bosses guarantee one item with origin matching the boss's lore.
- Shops stock by settlement economy.

## Tech Tags and Combos

Items can grant **techs** or add **tech tags**, which feeds the combo system ([combos.md](combos.md)).

- Some affixes grant a tag: `Searing` adds `fire` to the wearer's techs, `of the Tide` adds `water`.
- Legendary items may grant a **named tech or combo** tied to their history.
- Items never grant a tech outside the tag palette, and tags only apply to techs the character already has.
- Equipment that gives a rare tag combination is a strong reason to hire or swap mercenaries.

```yaml
affix:
  id: searing
  type: prefix
  effect: "+4 fire damage"
  grants_tag: fire
  cost: 2
```

## Descriptions

Template: `{adjective} {base}. {material_line} {history_line} {affix_flavor}`

Example: "A pale blade that never warms in the hand. Forged of moonsteel by the sun court's smiths, it still remembers the queen's last order."
