# Architecture

The game runs in a **web browser**, on desktop and mobile. The browser talks to **one address**, the gateway. Everything behind it can change without changing the game in the browser.

```
        Browser (Phaser + TypeScript)
     draws the game, menus, sound, input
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

| Part | Built with | Job |
|---|---|---|
| Browser game | Phaser 4, TypeScript | shows the game and sends the player's actions |
| Gateway | Elixir | keeps many players connected at once, passes messages, chat and presence |
| Web services | Go | login, saved characters, trading, payments |
| World server | Rust | generation, monsters, battles. The only part that decides what happens in a world |

## In the Browser

The browser only shows the game. It never decides damage, drops or who wins, so there's little to download and little to cheat with.

How we keep it fast **(proposed)**:

- **Load only what's needed.** Start with the menus and the current region, then load the rest in the background. A world uses one theme, so only that theme's art is downloaded.
- **React right away.** The player's own character moves and buttons respond without waiting for the server. The server corrects the browser if they disagree.
- **Menus are normal web pages** drawn over the game, so text stays sharp and works well on phones.

[Phaser](https://phaser.io) is free and open source (MIT license), including for games that make money.

**First test:** a battle with 15 characters and lighting on a real iPhone and a cheap Android phone. If it's too slow, we rethink before building more.

## Built to Scale (proposed)

- **Each world runs on one world server**, and each server runs many worlds. More players means adding more servers.
- **Any gateway can serve any player.** It passes their messages to whichever server runs the world they're in.
- **World servers save regularly**, through the web services. If one crashes, its worlds restart on another from the last save.
- **Worlds sleep** when nobody needs them, so they cost almost nothing.

## Who Runs the World

Our servers run every world for now.

| Player | World is open when |
|---|---|
| Free | the owner is playing |
| Bought the game | the owner is playing |
| Subscriber | always |
| Abandoned world (no owner) | a hero is inside **(proposed)** |

## Build Order (proposed)

All three languages stay. This is only the order, following the [prototypes](gameplay/prototypes.md):

1. **Browser game and world server**, for prototypes 1 to 6. Both run on your own computer, for free.
2. **Gateway**, for prototype 7, when a second player joins.
3. **Web services and database**, for prototype 8, with accounts and the shop. Real players need paid servers from here.

## Costs and Risks

- **We pay to run every world.** Free players are limited to 2 players per world, and a world closes when its owner leaves.
- **Buyers pay once but use our servers for as long as they play.** The price has to cover that. Prototype 8 measures the cost.

## Later: Self-Hosting

This waits for a desktop download, since a browser tab can't reliably host a world for others.

- Anyone can download it, including free players.
- Self-hosters only run the **Rust world server**, built into the download. Nobody has to install Elixir, Go or a database.
- Their world server connects out to our gateway, and visitors join through the gateway too. Players don't need to set up their router.
- Verified play needs an internet connection. **Modded play can be fully offline.**
- Our servers still store verified characters and roll valuable items ([cheating](gameplay/multiplayer.md#cheating-and-mods)).
