# Architecture

The player's app talks to **one address**, the gateway. Everything behind it can change without changing the app.

```
          Player's app (Godot or Unity)
                     │  one connection
                     ▼
            Gateway (Elixir)
     connections, chat, parties, lounge
          │                      │
          ▼                      ▼
   Web services (Go)       World server (Rust)
   accounts, characters,   runs worlds and battles,
   shop, payments          generates worlds
          │
          ▼
      PostgreSQL
```

| Part | Language | Job |
|---|---|---|
| Gateway | Elixir | keeps players connected, passes messages, chat and presence |
| Web services | Go | login, saved characters, trading, payments |
| World server | Rust | generation, monsters, battles. The only part that decides what happens in a world |

The split of languages is decided. Putting the running of worlds in Rust, beside generation, is **(proposed)**.

## Who Runs the World

| Player | World server runs on | Open when |
|---|---|---|
| Free | our server | the owner is playing |
| Bought the game | their PC or phone | the owner is playing |
| Subscriber | our server | always |
| Abandoned world (no owner) | our server | a hero is inside **(proposed)** |

## Self-Hosting (proposed)

- Self-hosters only run the **Rust world server**, built into the game. Nobody has to install Elixir, Go or a database.
- Their world server connects out to our gateway, and visitors join through the gateway too. Players don't need to set up their router.
- Our servers still store verified characters and roll valuable items ([cheating](gameplay/multiplayer.md#cheating-and-mods)).
- Phones pause apps in the background, so a world hosted on a phone stops when its owner switches apps.

## Costs and Risks

- **Free players use our servers.** This is the main running cost. The limits are 2 players per world, and the world shuts down when its owner leaves.
- **Three languages is a lot for a small team.** Suggestion: build the Rust world server first, since the prototypes need it. Add the gateway and web services when we test online play.

## Client Engine

We need one engine, because supporting both would mean building the app twice. Suggestion: build the battle prototype in **Godot**, and move to Unity only if it fails on phones, performance or tools. See W5 in [open questions](open-questions.md#needs-your-decision).
