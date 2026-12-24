# Sekai Layer

A video game built on **procedural generation**. Every playthrough is a seeded world with its own geography, history, people, monsters, bosses and quests. Same seed gives the same world.

A multiplayer RPG in the style of *Chrono Trigger*, with active-time battles. Monsters are visible on the world map, in dungeons and in locations. Touching one starts a battle, and other players can join in. Each player fields a team of 3 (a main character plus hired mercenaries), and characters can combine attacks into combos, including with other players' characters. Each player owns their own world, generated when it's needed. There is also one shared world, a lounge where players who have conquered their first world can meet.

> Status: early design. Genre and core mechanics are set; engine, platform and many details are open (see [Open Decisions](#open-decisions)).

## Pillars
[update]The hero wakes up without memory of who they are. All they remember is being defeated in battle and having thought they died. The story slowly unravels that they did die, however because they were deemed a hero their body was restored and a new soul was placed into them by the heavens. This is a spoiler though, so we don't want to cue the players in on this. When the player defeats the final boss for the first time, they find out there is a bigger calling. Their soul is now unbound to their world. They can transmigrate to another world where the hero was defeated (a new world) or transfer to another world and help that player. Players can only own one world at a time, but once they have conquered their initial world they gain the ability of the heavens. Should we put this mechanic in gameplay? The ability of the heavens basically lets them visit other worlds and summon mercenaries to their party from other worlds.[/update]

1. **Coherent worlds.** Content is generated in layers (world, lore, NPCs, and so on), and each layer reads the ones before it. A frozen region has frost monsters, fur traders and ice relics.
2. **Deterministic seeds.** A single master seed reproduces a whole world, which makes it shareable and debuggable.
3. **Authored structure, generated content.** Bosses, legendary items and story arcs follow hand-designed shapes. The generator fills them in.
4. **Everything connects.** Settlement problems, NPC secrets, faction conflicts and monster lore feed the scenario generator.

[update]Each world is generated from a bank of options. We will create those options later, so there will be a permutation of choices that can be set and made. There is a possible game over scenario where the world gets abandoned, if the player dies more than 3 times. That world gets abandoned. The bosses and monsters from that abanonded world grow stronger by defeating that hero. Upon final defeat. The hero is transported to another world, levels, items, and everything carry over.[/update]

## Documentation Map

| Folder | Purpose | Entry point |
|---|---|---|
| [`procedural/`](procedural/README.md) | How content is generated: worlds, lore, NPCs, items, monsters, bosses, scenarios | [procedural/README.md](procedural/README.md) |
| [`gameplay/`](gameplay/README.md) | How the game plays: genre, core loop, controls, progression | [gameplay/README.md](gameplay/README.md) |

Unresolved design questions from every doc are tracked in [open-questions.md](open-questions.md).

New folders get added to this table as they're created.

## How the Pieces Fit

```
gameplay/      defines what the player does
    │              (verbs, loop, progression, combat style)
    ▼
procedural/    defines what the player does it in
                   (worlds, lore, NPCs, items, monsters, bosses, scenarios)
```

Gameplay decisions constrain generation. For example, turn-based combat changes how monster stats and boss patterns are built. Generation specs should be revisited once gameplay is settled.

## Open Decisions

- Engine and language [update]Let's use unity, but we can weigh out our options. I want lightweight graphics for now. Paid players can have the option of better graphics with self hosting[/update]
- Perspective (2D or 3D) [update]I need to research what these options mean.[/update]
- Players per world and server model [update]This will also determine our stack. Should we use something like rust, go, elixir for the backend so that this is as fast as possible[/update]
- World scale (one continent, a planet, many worlds)
- When content is generated: build time, new world, or lazily during play [update]we will determine this later, ideally I want it to happen upon spawning in a new world. However I also want a seamless uninterrupted experience. We'll create benchmarks for this later.[/update]

Gameplay questions (turn model, combo trigger, loot, progression) are tracked in [gameplay/README.md](gameplay/README.md).
