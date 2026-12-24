# Party Members

> Renamed from `mercenaries.md`. The text below still says "mercenary" until the open party member questions are answered.

Each player fields a team of 3: the **main character** plus up to **2 mercenaries** ([multiplayer.md](multiplayer.md#teams)). This file defines how mercenaries work.

> Status: **proposed**. These are my starting rules, not yet confirmed. Edit anything you disagree with. Numbers are placeholders.

## Core Rules

| Rule | Proposal | Why |
|---|---|---|
| Slots | 2 active mercenaries | team of 3 is decided |
| Control | the hiring player controls them in battle | one player, three characters |
| Where to hire | settlements: taverns and guild halls | ties into [world generation](../procedural/world.md#settlements) |
| Cost | one-off hire fee, no upkeep | simple, and avoids a gold drain that punishes casual play | [update]no hire cost, the player can switch them in and out at any time[/update]
| Ownership | **per-player copies** | many players can hire the same mercenary, with no first-come conflicts in a shared world |
| Roster | you can own more than 2, with 2 active | lets players swap for combos and for different fights |
| Swapping | only outside battle, in a safe location [update]players must go to a certain place like a tavern to switch characters, paid players can switch at any time[/update] | stops swapping mid-fight to dodge a fight |
| Equipment | the player equips them like the main character | gear matters for tech tags ([items](../procedural/items.md#tech-tags-and-combos)) |
| Leveling | they earn XP as active team members, capped at the player's main character level | keeps them relevant without a separate grind |[update]No, only the player levels up. The mercenaries always stay at the same level as the character[/update]
| Death | knocked out in battle, revived after it ends. **No permadeath** | permadeath is hard to justify against a paid hire fee |[update]No permadeaths, ever. However there is a team death, if all characters die then they wake up at the nearest inn. Revived with full hp. Each player only gets 3 deaths per world, until that world gets abandoned. Paid players get 5, with the ability to restore deaths. We'll make a prayer function later where they can pray to the goddess for a fee to reset each death.[/update]
| Dismissal | free at any time, and they stay on your roster | no regret on a bad hire |

## Loyalty (kept simple) [update]No, perhaps mercenaries is a bad word for party member. we can rethink this[/update]

Each mercenary has a **loyalty** value from 0 to 10.

- **Rises:** winning battles together, completing their personal quest, trait-matching choices (an idealist likes helping the weak).
- **Falls:** leaving them benched for a long time, choices that go against their traits, party wipes.
- **At 0:** they quit and return to the settlement where they were hired. They can be hired again for a fee.
- **At high loyalty:** unlocks their personal quest, and a unique tech or combo tag as the reward.

Loyalty never reduces their battle stats. It gates **rewards**, so it's never punishing.

## Availability

- Each settlement offers **0 to 3** mercenaries, more in larger ones ([npc.md](../procedural/npc.md#mercenaries)). [update]each world will give the player access to 3-5 different mercs or characters that can be added to their party.[/update]
- Rare and Epic mercenaries come from quests, dungeons or specific places.[update]No rare and epic mercs, they're just all the same tier[/update]
- Stock **refreshes** over time and with world events, so there's always a reason to look again. [update]No, mercs or party members are set. We'll define this somewhere else in this doc.[/update]
- Every tech tag in the palette is offered by at least one purchasable mercenary, so any combo can be built.

## Mercenaries in Battle

- Mercenaries have their **own ATB gauge** and speed, like any character.
- They take part in combos the same way as the main character (see [combos.md](combos.md)).
- Combo consent for a mercenary belongs to its controlling player.
- A player alone in the world has **wait mode**, which covers all three characters.

## Multiplayer

- Mercenary copies are **per-player**, so two players can hire "Dahn Ruskel" and both fight alongside their own copy.
- When visiting another player's world, you bring your own team, and your roster comes with you.
- Mercenaries are hired in the **world you're in**, and the roster belongs to the **player**, not the world.

## Open Questions

- Hire fee scale versus the early-game economy
- Maximum roster size (or unlimited?)
- Whether a mercenary can be traded between players
- Whether mercenaries have their own dialogue or party banter in battle
- Whether the main character and mercenaries differ in progression (skill trees, class changes)

[update]mercenaries might be a bad word, these are just party members that can be recruited. Each world may have their own incarnatin of a recruitable party member, they don't have a name rather carry a title such as the Heavenly Demon. Each recruitable party member is based on a class, the main character is allowed to change classes and has access to the class of a character it has recruited.

equipment does not stay with the recruitable character, rather it stays in the slot the character is called into. There are three slots, the main character, character 1 and character 2. The main character is not removable.
[/update]

## Classes

TBD. This section will hold the full list of classes, with the title of the party member for each (P2 in [open-questions.md](../open-questions.md#party-members-and-classes)).

## Procedural Link

Generation rules (class, stats, techs, hire cost, personal arc) are in [`../procedural/npc.md`](../procedural/npc.md#mercenaries).
