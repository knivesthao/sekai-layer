# Assets

Where the art, sound and fonts come from. The style is **pixel art seen from above, with modern lighting**.

There's no single free library that covers the whole game. There are several large ones, and free art is enough to build the prototypes and much of the first theme. Expect to make or commission bosses, party members and combo effects.

## License Rules

"Free" doesn't always mean safe for a paid game. App stores and consoles add copy protection (DRM), which some licenses forbid.

| License | Use it? | Why |
|---|---|---|
| **CC0** | yes | no conditions, credit optional |
| **OGA-BY** | yes, with credit | made to allow stores with DRM |
| **CC-BY** | avoid | OpenGameArt reads it as not allowed where there's DRM |
| **CC-BY-SA** | avoid | same DRM problem, and our edits must be shared under the same license |
| **GPL** | avoid | unclear how it applies to art in a closed-source game |
| "Free" with custom terms | read them first | often no commercial use or no redistribution |

If a file offers several licenses, we can choose one. This is a working rule, not legal advice.

- **Record every file** when it's added: source link, author, license and date. The game's credits screen is built from that list.
- **This repository is public.** Only commit art whose license allows redistribution. Bought asset packs usually don't, so keep those in private storage.

## Sources

Checked 2026-12-24.

| Source | What's there | License |
|---|---|---|
| [LPC character generator](https://github.com/LiberatedPixelCup/Universal-LPC-Spritesheet-Character-Generator) | bodies, hair, armor and weapons in layers that fit together | mixed, listed per file. About 11,600 of 13,900 files (84%) are CC0 or OGA-BY |
| [Ninja Adventure](https://pixel-boy.itch.io/ninja-adventure-asset-pack) | 50+ characters, 30+ monsters, 9 bosses, tilesets, a world map, 100+ sounds, 37 music tracks, interface | CC0 |
| [Kenney](https://kenney.nl/assets) | tiles, interface, icons, sounds in many styles | CC0 |
| [OpenGameArt](https://opengameart.org) | the largest mix, uneven quality | set per item, so filter by license |

## Which Set to Build On

Mixing packs looks messy, because each has its own size and palette. Ninja Adventure uses 16×16 tiles, while LPC uses 32×32 tiles with 64×64 characters.

- **Prototypes: Ninja Adventure.** One download covers characters, monsters, maps, sound and music in a matching style, and its East Asian look suits Murim.
- **Final game: decide after the battle prototype** (A1 in [open questions](open-questions.md#later)). LPC is the strongest free candidate, since layered gear suits a game with many classes and equipment. **Its gap is spears:** none of the spear files have a safe license, so we'd draw our own. Blades, staffs and maces are well covered, and bows partly.

## What Free Art Won't Cover

| Need | Plan |
|---|---|
| Story bosses and world-shatterers | custom |
| Party members, such as the Heavenly Demon | custom, or LPC layers with custom parts |
| Combo and ultimate motions, 12 in total | custom, see [combos](gameplay/combos.md#animations) |
| Element effects, 2 background animations recolored for 6 elements | start free, polish later |
| Less common themes, such as Neon Sprawl | search again when we reach that theme |
| Logo, store images, main music | custom |
