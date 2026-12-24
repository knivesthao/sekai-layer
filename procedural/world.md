# World Generation

Worlds are **built ahead of time** and kept in a pool, so players never wait for one ([multiplayer](../gameplay/multiplayer.md#getting-a-world)). Each has one [theme](themes.md) and one [tier](../gameplay/multiplayer.md#world-tiers), from E to S. The seed chooses from the theme's bank and arranges it.

## Pipeline

1. **World traits**: roll global character.
2. **Map**: place regions on a grid or Voronoi graph.
3. **Climate**: assign temperature and moisture per region.
4. **Biomes**: derive from climate plus elevation.
5. **Features**: rivers, ruins, landmarks, resources.
6. **Settlements**: place by resources, water and defensibility.
7. **Connections**: roads and sea lanes between settlements.
8. **Maps**: build the three playable map types (see below).
9. **Monster placement**: place encounter groups on every map ([monsters.md](monsters.md#map-placement)).

## Map Types

The game plays on three kinds of map, all containing visible monsters ([`../gameplay/exploration.md`](../gameplay/exploration.md)).

| Map | Built from | Notes |
|---|---|---|
| **World map** | the region graph | regions are areas, settlements and dungeons are enter-able nodes |
| **Location** | a settlement, ruin or camp | small walkable map with NPCs, shops, optional monsters |
| **Dungeon** | a ruin or natural feature | room graph from [scenarios.md](scenarios.md#dungeons) |

Each map gets its own seed (`hash("region:<id>/map:<kind>:<n>")`), so it regenerates identically for all players. Locations also carry `safe: true | false` (a safe location has no monsters).

Monster-free zones: settlements by default, plus start areas. Danger rises with distance from the start, as in the curve below.

## World Traits

| Axis | Options |
|---|---|
| Age | young, mature, ancient, dying |
| Magic | absent, rare, common, saturated |
| Water | arid, balanced, oceanic |
| Climate bias | frozen, temperate, scorched |
| Tone | grim, hopeful, strange, mythic |
| Sky | single sun, twin suns, broken moon, no stars |

Traits become tags inherited by every later layer (`ancient`, `magic_saturated`, `arid`).

## Regions

```yaml
region:
  id: r07
  name: "Hollowmere"
  seed: <derived>
  elevation: 0.2        # 0..1
  temperature: 0.4
  moisture: 0.9
  biome: marsh
  danger: 3             # 1..10, grows with distance from start
  tags: [wet, fungal, ancient]
  features: [sunken_temple, peat_mines]
  neighbors: [r03, r08, r12]
```

**Size:** the first world should take about 10 hours, so start with **12 regions** (proposed). With 10 to 15 story bosses, that's about one per region. Test this before making larger worlds.

## Biome Table

| Temperature \ Moisture | Dry | Mid | Wet |
|---|---|---|---|
| Cold | tundra | taiga | frozen marsh |
| Mild | steppe | forest | marsh |
| Hot | desert | savanna | jungle |

Elevation > 0.8 overrides to mountain; < 0.1 with water becomes coast or sea.

## Features (roll 1 to 3 per region)

Weighted by biome tags.

- **Natural**: crater lake, glass dunes, singing caves, bone forest, floating rocks
- **Ruin**: sunken temple, toppled colossus, abandoned fortress, buried city
- **Resource**: ore vein, rare herb, crystal field, salt flats
- **Strange**: time-slip glade, endless fog, inverted waterfall, dead zone

## Settlements

| Type | Population | Requires |
|---|---|---|
| Camp | 10 to 50 | anywhere |
| Village | 50 to 300 | water, food source |
| Town | 300 to 2k | crossroads or river |
| City | 2k to 20k | harbor, rich resource or trade hub |
| Citadel | any | defensible high ground, active threat |

Each settlement rolls: **name** (culture grammar), **economy** (what it produces and needs), **ruler type**, **one problem**, **one secret**. The problem and secret feed [scenarios.md](scenarios.md).

```yaml
settlement:
  name: "Ashkel"
  type: town
  region: r07
  economy: {exports: [peat, eel], imports: [grain, iron]}
  ruler: guild_council
  problem: tainted_wells
  secret: council_hides_old_plague_pit
  tags: [poor, superstitious]
```

## Danger Curve
`danger = clamp(1 + distance_from_start * k + biome_modifier + lore_modifier, 1, 10)`

Danger sets monster levels within the world's tier ([monsters.md](monsters.md)), loot quality ([items.md](items.md)) and boss placement ([bosses.md](bosses.md)).

## Still to Design: Building the Worlds

The pipeline above says what a world contains. How we'll actually build worlds is still open (W15 in [open questions](../open-questions.md#later)):

- **First theme:** which of the [10 themes](themes.md) do we build first, as the test case?
- **Bank size:** how many maps, monsters, bosses, NPCs and quests does a theme need before its worlds stop feeling the same?
- **Who makes the content:** what's made by hand, and what do tools help with?
- **Maps:** are they fully generated, or assembled from handmade pieces?
- **Quality check:** how do we make sure a world can be finished and is fun before it enters the pool?
- **Pool size:** how many worlds do we keep ready for each tier?
