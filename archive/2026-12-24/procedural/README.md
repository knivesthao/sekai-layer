# Procedural Generation Spec

Design docs for generating worlds, lore, NPCs, items, monsters, bosses and scenarios. Every generator is **deterministic**: same seed in, same content out.

Part of [Sekai Layer](../README.md). Gameplay decisions in [`../gameplay/`](../gameplay/README.md) shape these specs.

## What These Files Are

Each file below is a **specification for one generator**, written before any code. A file describes what the generator produces (schemas), how it builds it (pipeline and tables), and which other layers it reads from. This README holds the rules they all share (seeds, tags, weighted tables, rarity, names), so read it first.

How to use them:
- **Designing:** edit the tables and rules to change what the world feels like.
- **Implementing:** treat each file as the contract for one module, with the schemas as the data types.
- **Writing content:** add entries to the tables, using the tag system to control where they appear.

## Files

| File | Generates | Depends on |
|---|---|---|
| [world.md](world.md) | Planet traits, regions, biomes, settlements | seed |
| [lore.md](lore.md) | Creation myth, eras, factions, conflicts | world |
| [npc.md](npc.md) | Characters, motives, relationships, hireable mercenaries | world, lore |
| [items.md](items.md) | Gear, relics, consumables | world, lore |
| [combos.md](combos.md) | Techs and combos from a fixed tag palette | world seed (palette is static) |
| [monsters.md](monsters.md) | Creatures, ecosystems, encounter groups, map placement | world |
| [bosses.md](bosses.md) | Multi-phase encounters | monsters, lore |
| [scenarios.md](scenarios.md) | Quests, events, dungeons | everything |

Generate in the order above. Each layer reads the output of earlier layers and never edits it.

## Core Rules

### 1. Seed hierarchy
One master seed derives child seeds by hashing a path string. Adding a new generator never changes existing output.

```
master_seed
 ├─ hash("world")                  → world seed
 ├─ hash("region:<id>")            → region seed
 ├─ hash("region:<id>/npc:<n>")    → NPC seed
 ├─ hash("region:<id>/monster:<n>")
 └─ hash("lore/era:<n>")
```

Use a small seedable PRNG (e.g. mulberry32 or PCG). Never use the global random.

### 1b. A world is a unit
The game is a multiplayer, *Chrono Trigger*-style RPG (see [`../gameplay/`](../gameplay/README.md)). Everything here is generated **per world**:

```yaml
world:
  id: w001
  owner: null            # a player id; null for the shared lounge
  seed: <master seed>
  state: {flags: {}, defeated: [], modified: []}
  access: open           # later: locked, friends, invite list (VIP feature)
```

- The master seed in section 1 is the **world seed**. Every client regenerates the same content from it.
- Only **state** (flags, defeated monsters, changes) is stored and synced, since all generated content can be rebuilt from the seed.
- Characters and teams live outside any world, so players can visit other worlds.

### 2. Tags drive everything
Entities carry **tags** (`cold`, `holy`, `ruined`, `maritime`, `undead`). Tables are filtered and weighted by tags, so a frozen region produces frost monsters, fur-trading NPCs and ice-themed relics without any special-casing.

- Each generated thing inherits tags from its parent (region → NPC → item).
- Table entries list `requires`, `forbids` and `boosts` tags.

### 3. Weighted table format
All tables use this shape:

```yaml
- id: frost_wyrm
  weight: 3
  requires: [cold]
  forbids: [tropical]
  boosts: {ancient: 2}     # weight multiplier when parent has the tag
  adds_tags: [draconic, ice]
```

Roll: filter by `requires`/`forbids`, multiply weight by matching `boosts`, pick by weighted random.

### 4. Rarity and power budget
Shared tier scale used by items, monsters, bosses and NPCs:

| Tier | Name | Weight | Budget |
|---|---|---|---|
| 0 | Common | 60 | 1 |
| 1 | Uncommon | 25 | 2 |
| 2 | Rare | 10 | 4 |
| 3 | Epic | 4 | 8 |
| 4 | Legendary | 1 | 16 |

Budget is spent on stats and traits. Powerful perks must be paid for with drawbacks, which keeps output balanced.

### 5. Names
Names come from **syllable grammars** per culture (see [lore.md](lore.md#cultures-and-naming)). A culture owns a phoneme set, so everything it names sounds consistent.

### 6. Coherence pass
After generating a layer, run a pass that fixes contradictions (a desert port with no coast, a god of the sea in a landlocked culture). Prefer rerolling the offending entry with the next child seed over patching it.

## Output Format
Generators emit plain JSON or YAML matching the schemas in each file, plus a human-readable summary. Prose is built from templates filled with generated fields, not free-form text.

## Gameplay Constraints

Decided in [`../gameplay/`](../gameplay/README.md) and honored by these specs:

- **Active-time battles.** Speed fills gauges. Attacks have wind-ups instead of "next turn" warnings.
- **Visible monsters** on the world map, in dungeons and in locations. Monsters are placed as **encounter groups**.
- **Drop-in battles.** Monster and boss HP scale with participants.
- **Teams of 3.** A main character plus up to 2 hired mercenaries, which are generated NPCs.
- **Combos.** Techs carry tags, and combos are generated from tag pairs.
- **Player-owned worlds**, each generated when needed, plus one shared lounge.

## Open Questions
- Target engine and language
- Scale: one continent, a planet, or many worlds?
- Is content generated at build time, on new world, or lazily during play?
- Players per world (sets encounter size and scaling limits)
