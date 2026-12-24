# Procedural Generation Spec

Design docs for building worlds. Each world is a **permutation of prepared content**: we fill a bank for each theme first, then a seed picks from it and arranges it. Same seed in, same world out.

Part of [Sekai Layer](../README.md). Gameplay decisions in [`../gameplay/`](../gameplay/README.md) shape these specs.

## What These Files Are

Each file below is a **specification**, written before any code. A file describes what the generator produces (schemas), how it builds it (pipeline and tables), and which other layers it reads from. This README holds the rules they all share (seeds, tags, weighted tables, rarity, names), so read it first.

How to use them:
- **Designing:** edit the tables and rules to change what the world feels like.
- **Implementing:** treat each file as the contract for one module, with the schemas as the data types.
- **Writing content:** add entries to the tables, using the tag system to control where they appear.

## Files

| File | Covers | Source |
|---|---|---|
| [themes.md](themes.md) | the 10 world themes and what each one's bank needs | set |
| [world.md](world.md) | regions, biomes, settlements, maps | bank, arranged by seed |
| [lore.md](lore.md) | main backstory and world stories | set, and bank |
| [npc.md](npc.md) | characters, relationships, feelings | bank |
| [monsters.md](monsters.md) | monsters, groups, placement, HP | bank |
| [bosses.md](bosses.md) | ranks, phases, attacks | bank |
| [scenarios.md](scenarios.md) | quests, events, dungeons | bank |
| [items.md](items.md) | gear, legendaries, crafting | legendaries set, other gear rolled |
| [combos.md](combos.md) | combo list | set |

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
  access: open           # open | locked (paid)
  theme: murim
  tier: E                # E | D | C | B | A | S
  status: owned          # unused | owned | conquered | abandoned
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

### 4. Ranks and tiers
There's no single rarity scale. Each kind of content has its own:

| Content | Scale |
|---|---|
| Items | normal, magic, rare, legendary |
| Monsters | regular, elite |
| Bosses | lieutenant, general, overlord, plus superbosses |
| Worlds | E, D, C, B, A, S |
| Party members | none |

### 5. Names
Names come from the theme's bank, grouped by culture so that everything one culture names sounds consistent ([themes.md](themes.md#what-each-theme-needs)).

### 6. Coherence pass
After generating a layer, run a pass that fixes contradictions (a desert port with no coast, a god of the sea in a landlocked culture). Prefer rerolling the offending entry with the next child seed over patching it.

## Output Format
Generators emit plain JSON or YAML matching the schemas in each file, plus a human-readable summary. Prose is built from templates filled with generated fields, not free-form text.
