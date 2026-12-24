# Open Questions

Every unresolved design question, with a link to the section it comes from.

**How to use this file**
1. Write your answer on the question's `Answer:` line.
2. Update the linked section(s) to match.
3. Delete the question here and add a row to [Answered](#answered).

IDs are permanent. Don't renumber or reuse them.

- **Conflict** means two places in the docs disagree and one needs to win.
- **New** means the question isn't written in the source doc, but your `[update]` notes raise it.

## Answer These First

- [M1](#paid-features): pricing, and what each paid tier includes. **In discussion**
- Paid features: 
- pay for the game, allows the user to download and install the game onto their PC or phone and host their own worlds
- pay monthly subscription fee, lets us host the world for them. basically like paying for the game, get all the same features, but the server is on our side now. the one benefit is that users keep their worlds running even while they aren't active, this allows them to collect exp.
- [S1](#story-death-and-world-bosses): when players can start visiting other worlds
- only after they conquer their first world, the back story needs to be revealed that they were chose by the goddess to be a world saving hero. they can transmigrate to a new planet.
- [W2](#world-and-servers): how many players fit in one world
- the shared world acts like a lounge for meeting people, special events, etc. maybe we will make it a milestone to create a super map with difficult monsters here later on

**Deferred by you:** [P2](#party-members-and-classes) (class list) and [K1](#combos) (what decides a combo).

how many different combinations of combos would we have if it is based on this:
combos based on element (light x light, light x dark, light x fire, etc. do we have our elements defined yet? maybe fire, wind, water/ice, rock, light, dark - the elements need to have a circular weakness with light and dark being each other's weakness, water beats fire, fire beats air, air beats rock, rock beats water. maybe we should call rock as matter instead? what four circular elements would you suggest that make sense?)
ultimates based on element (fire x ice x light, fire x ice x dark, ice x ice x ice, fire x fire x fire, light x light x light, dark x dark x dark, etc.)
combos based on weapons - same combinations with all the different weapons
ultimates based on weapons - same.

this will determine the different number of animations we need.
---

## World and Servers

**W2. How many players can be in one world at once?**
Options: 2 to 4, up to 16, or MMO-scale. Boss battles have no player limit, so this number is also the real boss-battle cap.

From: [README, Open Decisions](README.md#open-decisions), [genre](gameplay/genre.md#open-questions), [multiplayer](gameplay/multiplayer.md#open-questions), [procedural README](procedural/README.md#open-questions)
Answer: free players -- up to 2 (is this reasonable?). paid players unlimited

**W3. What is the server model, and which backend language (Rust, Go or Elixir)?**
Options for the model: dedicated servers, host-based co-op, or peer-to-peer.
From: [README, Open Decisions](README.md#open-decisions), [multiplayer](gameplay/multiplayer.md#open-questions)
Answer: Partly. The owner hosts their world while playing, and we host subscribers' worlds. The backend language is still open. let's decide on a good stack for speed, reliability, and connectivity.

**W4. What does "self hosting" mean for paid players?** (New)
Is it running their own world server, or only downloading better graphics? If they run the server, they can cheat on loot and levels that carry over to other worlds.
From: [README, Open Decisions](README.md#open-decisions), [multiplayer, Authority and Seeds](gameplay/multiplayer.md#authority-and-seeds)
Answer: we'll need a way to check tampering on players that self host, maybe we give them the ability to add mods or cheat by turning off some kind of always on monitoring, but that character then isn't allowed to travel to other players, only to other players that also turn off always on monitoring. self hosting does also give them access to better graphics since they run it themselves. same with paid subscription.

**W5. Is Unity final, or do we compare other engines first?**
From: [README, Open Decisions](README.md#open-decisions), [procedural README](procedural/README.md#open-questions)
Answer: what other options do we have? I want to keep graphics light weight. stick with shaded cell 2D like FF6 remake and newer 2D games

**W6. 2D or 3D?**
You wanted to research this. Options: 2D top-down, isometric 2D, or 3D.
From: [README, Open Decisions](README.md#open-decisions), [genre](gameplay/genre.md#open-questions)
Answer: explain to me what my options are and give me examples of games that use it.

**W7. How big is a world?**
One continent, a planet, or something else. Region counts are currently 12, 30 or 80.
From: [README, Open Decisions](README.md#open-decisions), [procedural README](procedural/README.md#open-questions), [world, Regions](procedural/world.md#regions)
Answer: I want the first initial world to take them about 10 hours to get through, if that makes sense.

**W8. When is a world generated, and what load time is acceptable?**
You prefer generating on spawn into a new world, without interrupting play. The benchmarks still need defining.
From: [README, Open Decisions](README.md#open-decisions), [procedural README](procedural/README.md#open-questions)
Answer: maybe we should pregenerate a bunch of free worlds that free users can inherit, same as paid users. paid users also get the ability to generate new worlds based on items (in case they want that legendary item and class to be in that world). also characaters have levels and worlds have tiers. level 1-20 is E tier world (starter), 20-40 D tier world, 40-60 C tier world, 60-80 B tier world, 80-95 A tier world, 95-100 S tier world. The highest tier world they can only generate based on their level sufficiency. The monsters keep those range in levels as well.

**W9. What can a visitor do in someone else's world?**
Can they change its story, kill its bosses or take its loot? Which rewards go home with them?
From: [multiplayer, World Model](gameplay/multiplayer.md#world-model), [multiplayer, Open Questions](gameplay/multiplayer.md#open-questions), [scenarios, Visiting Another World](procedural/scenarios.md#visiting-another-world)
Answer: They can only help kill monsters, not change the story.

**W11. What happens to a conquered world when its owner moves on?** (New)
Players can only own one world at a time. Is the old one deleted, kept read-only, or given to someone else?
From: [README, Pillars](README.md#pillars)
Answer: Given to someone else. Everything is reset. Mark it as conquered, when we run out of unused worlds then we can randomly give it to someone else.

**W12. Is there PvP?**
Options: none, duels, or arenas.
From: [genre](gameplay/genre.md#open-questions), [multiplayer](gameplay/multiplayer.md#open-questions)
Answer: No, not at the moment.

**W13. Which social features do we want?**
Candidates: friends list, parties, chat, emotes, trading, guilds.
From: [multiplayer, Social Features](gameplay/multiplayer.md#social-features-tbd)
Answer: friends list, parties, chat, emotes, trading. Paid users get access to a portion of experience from any monsters killed by a visitor. Otherwise they get full exp when engaged in the same battle. Only the player who owns the world can initiate boss battles. Unless they paid, this way we allow them to get level rushed.

## Story, Death and World Bosses

**S1. Do we make the "ability of the heavens" a gameplay mechanic?**
It unlocks after the first final boss, and lets players visit other worlds and summon party members from them. If visiting is locked until then, new players can't visit friends. Can they still host visitors?
From: [README, Pillars](README.md#pillars)
Answer: Yes. New players can't visit friends, but friends can visit them if the friends have the ability. We can make this an optional payment item to get it from the beginning.

**S2. Is a world abandoned on the 3rd death or the 4th?** (Conflict)
The README says "more than 3 times". The mercenaries doc says "only gets 3 deaths per world".
From: [README, Pillars](README.md#pillars), [party members, Core Rules](gameplay/party-members.md#core-rules)
Answer: It is abandoned, but not deleted. The monsters get stronger. The final boss absorbs a portion of the heros levels and that world gets upgraded. S tier bosses will max out at level 100, however their HP is increased for each hero's team that is killed. The first hero team gives the boss x2, the next with a .5 increase, and then only .25 afterwards up to the 5th hero killed. However the rare drop rate and item drops increase drastically with a fully maxed boss guaranteeing all the drops. The HP increase does not happen until the battle is over.

**S3. Whose death count goes up when you die in another player's world?** (New)
From: [party members, Core Rules](gameplay/party-members.md#core-rules)
Answer: only theirs, visitors are immediately ejected and a cool down is given before they can reenter. a special item can be bought to eliminate cool downs from a world where they were ejected.

**S4. Who plays an abandoned world, with its stronger bosses?** (New)
Is it the "world where the hero was defeated" that another player can transmigrate into? What happens to visitors inside when it's abandoned?
From: [README, Pillars](README.md#pillars)
Answer: it's a free world, any hero can enter it.

**S5. What does a player lose when their world is abandoned?** (New)
Levels, items and everything else carry over, so the only loss is story progress. Is that enough?
From: [README, Pillars](README.md#pillars)
Answer: nothing.

**S6. How does the prayer to the goddess work?**
Is the fee in-game gold or real money? Can it be used without limit? Is she the same goddess in every world?
From: [party members, Core Rules](gameplay/party-members.md#core-rules)
Answer: in game gold, in game gold can also be purchased for real money

**S7. Are bosses fixed at generation, or can player actions change them?**
Your note allows either. If a recruited character can become a boss, does the player lose that party member and their class?
From: [lore, Pipeline](procedural/lore.md#pipeline), [npc, intro](procedural/npc.md#npc-generation)
Answer: yes, they lose that party member. BUT they can summon another from the same class if they have access to that class. 

**S8. What are the boss ranks called?** (Conflict)
Lore uses "boss, sub final boss, final boss". The NPC doc uses "super, semi, final". The bosses doc uses "superboss" for optional bosses.
From: [lore, Pipeline](procedural/lore.md#pipeline), [npc, intro](procedural/npc.md#npc-generation), [bosses, intro](procedural/bosses.md#boss-generation)
Answer: you decide. I just want to follow the pattern of defeat a lower set to unlock a higher set and eventually unlocking the final boss. The superbosses are an exception to this.

**S9. Do 7 to 21 story bosses fit every world size?** (Conflict)
That's the total from 1 final boss, 2 to 4 sub bosses, and 2 to 4 bosses under each. The older placement rule of one boss per 3 to 5 regions gives a small world only 2 to 4.
From: [lore, Pipeline](procedural/lore.md#pipeline), [bosses, Placement](procedural/bosses.md#placement), [world, Regions](procedural/world.md#regions)
Answer: 7 is too little, we want at least 10+ and maybe we should keep the range from 10-15.

**S10. How do world-shattering bosses work?**
How do they appear, and is beating one counted per world, per player or for the whole game?
From: [bosses, intro](procedural/bosses.md#boss-generation)
Answer: they are just set bosses that aren't generated with each world. we can randomly insert them into each world. we'll define these based on popular myth.

**S11. How does the story bank work?**
Which themes are in it (murim, jianghu, superheroes and so on)? Does a world use one theme or a mix? How many options do we need at launch?
From: [lore, intro](procedural/lore.md#lore-generation), [README, Pillars](README.md#pillars)
Answer: one theme at a time. Why don't we have a mix of up to 10 for now. Create a list in a different md file for me.

**S12. Which parts of a world come from a preset bank, and which are still generated?** (New)
You've said lore is banked and combos are set. Are maps, NPCs, monsters and names banked too?
From: [lore, intro](procedural/lore.md#lore-generation), [procedural README, Core Rules](procedural/README.md#core-rules)
Answer: combos come from playable characters and are already set, legendary items are also set but they can't be found in the world only crafted from drops, everything else is lore.

**S13. How is the hero's secret revealed?**
Is it one fixed plot across all worlds, with clues placed in each? What's the story in the second world, once the player knows?
From: [README, Pillars](README.md#pillars), [gameplay README, Still To Define](gameplay/README.md#still-to-define)
Answer: we'll write out the main backstory later. this is the actual story, each world has it's own story but the backstory driving it explains how all the worlds are connected.

## Party Members and Classes

**P1. What do we call mercenaries now?**
Options: party members, companions, incarnations, or something else. The file name should change too.
From: [party members, Open Questions](gameplay/party-members.md#open-questions)
Answer: Partly. The file is now `party-members.md`. Confirm "party member" as the name used in the game.
Confirm, let's use that.

**P2. What is the full list of classes, and the title for each (such as the Heavenly Demon)?**
Each world offers 3 to 5, and "the rest may be discovered elsewhere". Where is elsewhere?
From: [party members, Availability](gameplay/party-members.md#availability), [multiplayer, Teams](gameplay/multiplayer.md#teams)
Answer: Deferred. There is a Classes section waiting for the list.
What's the combination if we do each weapon x each element?


**P3. How do you recruit someone, now that there's no hire cost?** (New)
Options: a quest, a story moment, beating them in battle, or meeting them at a tavern.
From: [party members, Core Rules](gameplay/party-members.md#core-rules)
Answer: ALL of those, some can be recruited only at the lounge, some can be purchased. The user has access to two ways of recruiting people, the ones from the world they own, and from the lounge. 

**P4. Can free players switch party members anywhere, or only at a tavern?** (Conflict)
The Cost row says at any time. The Swapping row says tavern only, with "any time" as a paid benefit.
From: [party members, Core Rules](gameplay/party-members.md#core-rules)
Answer: only at the tavern and special places, we want to limit them

**P5. Is loyalty removed, or replaced by the NPC feelings system?**
From: [party members](gameplay/party-members.md#party-members), [npc, intro](procedural/npc.md#npc-generation)
Answer: let's remove loyalty and keep NPC feelings system, recruitable characters from that world also use the feelings system. Characters summoned into your party using the heavens system don't go off the feelings system.

**P6. Do recruited characters and unlocked classes come with you to the next world?**
If so, what happens when the new world offers a class you already have?
From: [party members, Multiplayer](gameplay/party-members.md#multiplayer), [README, Pillars](README.md#pillars)
Answer: only unlocked classes. the characters don't go per se, rather their incarnation becomes available for you to summon into your world as a playable character.

**P7. How does the main character's progression differ from party members'?**
Do classes level separately? Can the main character mix abilities from two classes, as in Bravely Default?
From: [party members, Open Questions](gameplay/party-members.md#open-questions), [combat, Actions](gameplay/combat.md#actions), [gameplay README, Still To Define](gameplay/README.md#still-to-define)
Answer: the main character can mix in abilities from two different classes after level 30 and three different classes after level 60, but classes don't level separately. all party members are at the same level always.

**P8. What happens to gear in a slot when the new character can't use it?** (New)
Gear stays with the slot. For example, a mage could be called into a slot holding heavy armor. Or can every class wear everything?
From: [party members, Open Questions](gameplay/party-members.md#open-questions), [items, Categories](procedural/items.md#categories)
Answer: it automatically gets unequipped

**P9. Do party members have dialogue, banter or personal quests?**
From: [party members, Open Questions](gameplay/party-members.md#open-questions)
Answer: only party members that can be recruited from that world.

**P10. Is there a roster limit, and can party members be traded between players?**
From: [party members, Open Questions](gameplay/party-members.md#open-questions)
Answer: No limit and no trades. We'll create a market for people to purchase classes if they don't want to find them in each story.

## Combat

**C2. How does the ATB gauge work in detail?**
Needed: the speed formula, wind-up times, whether hits can interrupt, and whether a joiner's gauge starts empty.
From: [combat, Turn Model](gameplay/combat.md#turn-model-decided), [combat, Scaling With Joiners](gameplay/combat.md#scaling-with-joiners)
Answer: can you come up with something reasonable for me?

**C3. What stops a large group from trivializing a boss?** (New)
Boss stats lock when the battle starts, and any number of players can join after that. One player could start it alone, then 20 join.
From: [combat, Scaling With Joiners](gameplay/combat.md#scaling-with-joiners), [multiplayer, Teams](gameplay/multiplayer.md#teams), [bosses, Difficulty Scaling](procedural/bosses.md#difficulty-scaling)
Answer: Nothing. I want this to happen. I want users to try to get to A and S class worlds asap, as that's where most of the fun will be.

**C4. Whose level do elites and bosses scale to?** (New)
Options: the player who starts the battle, the world's owner, or the highest or average level present.
From: [exploration, Open Questions](gameplay/exploration.md#open-questions)
Answer: the world's owner.

**C5. How do HP, MP and damage scale?**
The six stats run from 10 to 99 and damage caps at 9999, but HP and MP aren't defined. The current monster HP table (10 to 400+) is far too low for that cap.
From: [combat, Stats and Elements](gameplay/combat.md#stats-and-elements-tbd), [combos, Combo Types](gameplay/combos.md#combo-types), [monsters, Stats by Tier](procedural/monsters.md#stats-by-tier)
Answer: come up with something for me

**C6. How is the limiter remover unlocked, and is there a new cap above 99?**
From: [combat, Stats and Elements](gameplay/combat.md#stats-and-elements-tbd)
Answer: no, level 100 is the max. The limiter on the stats can be removed through consuming an A class item. Players will always have their level cap and stats cap, however different classes offer enhancements to certain stats.

**C7. Which elements and status effects do we use?**
From: [combat, Stats and Elements](gameplay/combat.md#stats-and-elements-tbd), [procedural combos, Tech Tag Palette](procedural/combos.md#tech-tag-palette)
Answer: can you give examples here so I don't have to hop back and forth.

**C8. Whose luck counts for drops?**
Is it the highest luck in your own team of 3, or the highest among all players in the battle? And does each player get their own drops?
From: [combat, Stats and Elements](gameplay/combat.md#stats-and-elements-tbd), [combat, Scaling With Joiners](gameplay/combat.md#scaling-with-joiners), [multiplayer, Loot and Rewards](gameplay/multiplayer.md#loot-and-rewards)
Answer: highest in your own team of 3. drops are not shared, every user gets their own drops.

**C9. Does character movement in battle affect who gets hit?** (New)
Players can't reposition, but characters move on their own. If area attacks depend on position, hits will feel random. If movement is only visual, line and cone shapes need simpler rules.
From: [combat, Starting a Battle](gameplay/combat.md#starting-a-battle), [combat, Positioning](gameplay/combat.md#positioning), [bosses, Attack Patterns](procedural/bosses.md#attack-patterns)
Answer: No, the character movement is purely superficial. a wide range attack hits all members regardless. a boss that hits two or more players hits them regardless of where they are.

**C10. Is there a bonus for attacking a monster from behind, or a penalty for being ambushed?**
From: [combat, Map Advantage](gameplay/combat.md#map-advantage-tbd)
Answer: yes, you decide for now and document it somewhere.

**C11. What does an idle character do when their gauge is full?**
Options: skip, defend, or switch to auto-battle.
From: [multiplayer, Turn Synchronization](gameplay/multiplayer.md#turn-synchronization)
Answer: nothing, they don't have to take any action. they could just be there waiting for a tech or anything and that's fine.

**C12. What happens when a player leaves or disconnects mid-battle?**
From: [multiplayer, Joining Battles](gameplay/multiplayer.md#joining-battles)
Answer: scales down the difficulty if needed

**C13. If your team is wiped out but other players are still fighting, does it count as a death?** (New)
Can they revive you? Do you still get EXP if they win?
From: [party members, Core Rules](gameplay/party-members.md#core-rules), [multiplayer, Joining Battles](gameplay/multiplayer.md#joining-battles)
Answer: yes, unless they paid. then they get access to a special item that keeps them in the battle. other players can revive them, this is a benefit for paying for the game. the other play can kill the boss, and if the owner of the world isn't ejected then they get the experience ponts too, even if they died.

**C14. How close must you be to join, and what happens when a battle is full?**
You chose range over line of sight, but the distance isn't set. Caps are 3 players for regular monsters and 5 for elites. Do extra players queue or get locked out?
From: [exploration, Open Questions](gameplay/exploration.md#open-questions), [multiplayer, Joining Battles](gameplay/multiplayer.md#joining-battles)
Answer: yes, they get locked out. i'll let you determine what's close enough, maybe they need to be as close as the farthest character from the original party that initiated the battle.

## Combos

**K1. What decides which combo you get?**
Combos are now a fixed set. Is each one tied to a pair of classes, a pair of techs, or a pair of tech tags? If it's classes, tech tags may not be needed at all.
From: [combos, Triggering a Combo](gameplay/combos.md#triggering-a-combo), [combos, Procedural Hooks](gameplay/combos.md#procedural-hooks), [procedural combos](procedural/combos.md#tech-and-combo-generation)
Answer: tied to tech tags.

**K2. Can any two characters with full gauges combo, or only certain pairs?**
From: [combos, Triggering a Combo](gameplay/combos.md#triggering-a-combo)
Answer: from the same team they need full gauges to combo.

**K3. What does a combo or an ultimate cost?**
Does an ultimate need all three gauges full? Is there an MP cost as well?
From: [combos, Combo Types](gameplay/combos.md#combo-types)
Answer: yes, there is an MP cost. the cost of the skill. a combo is basically a skill that is used with a skill from another character.

**K4. How does learning a combo by seeing it work?**
Is watching once enough? Must you be in the battle, and must you already have the right classes?
From: [combos, Multiplayer Considerations](gameplay/combos.md#multiplayer-considerations)
Answer: you must be in the battle when another player uses it and have the right class.

**K5. For a cross combo, does only your main character's gauge need to be full, or your whole team's?**
From: [combos, Combo Types](gameplay/combos.md#combo-types)
Answer: only the relevant characters from your team. other player's teams are free anytime, so at the least one of your characters need to have a full gauge

**K6. What limits cross combos?** (New)
Borrowing another player's character is free, so a paid player may never have a reason to do a normal attack. Options: a cooldown, an MP cost, or lower damage.
From: [combos, Combo Types](gameplay/combos.md#combo-types), [combos, Triggering a Combo](gameplay/combos.md#triggering-a-combo)
Answer: nothing, that's what paid players get

**K7. What makes up a cross ultimate, and can cross combos break the 9999 cap?**
Is it your main character plus two outside characters, or two of yours plus one?
From: [combos, Combo Types](gameplay/combos.md#combo-types)
Answer: any character with at least one from your party. combos can break the 9999 cap but hit only once, but ultimates can break and do multiple hits

**K8. Can a paid player borrow a free player's character?** (New)
Also, what happens to a queued cross combo if the borrowed character is knocked out or leaves?
From: [combos, intro](gameplay/combos.md#combo-system), [combos, Triggering a Combo](gameplay/combos.md#triggering-a-combo)
Answer: yes.

## Items and Economy

**I1. Do the four Diablo-style tiers replace the five-tier scale everywhere?** (Conflict)
Items are now normal, magic, rare and legendary. Monsters are regular and elite. The shared scale still has five tiers and a point budget. Do we keep the budget and item drawbacks?
From: [items, intro](procedural/items.md#item-generation), [monsters, intro](procedural/monsters.md#monster-generation), [procedural README, Rarity](procedural/README.md#4-rarity-and-power-budget)
Answer: please give examples on here so I don't have to go back and forth between different documents. I don't know what five tiers and point budget you're talking about.

**I2. How are rare and legendary items identified?**
Is it a scroll, an NPC or a fee? Can unidentified items be traded?
From: [items, intro](procedural/items.md#item-generation)
Answer: an NPC or an item for paid users, we'll call it heavens looking glass

**I3. Are legendary items hand-designed or randomly rolled?** (Conflict)
The Legendary section says hand-designed shapes with a story. Your note says stats are decided when the item is identified. It could be both: a fixed power with rolled numbers.
From: [items, intro](procedural/items.md#item-generation), [items, Legendary Items](procedural/items.md#legendary-items-tier-4)
Answer: both, fixed power that falls within a range of rolled numbers. look at diablo 3 and 4 for examples.

**I4. How do the two hand slots work?**
Are there two-handed weapons, dual wielding and shields? Shields aren't in your new list. Which classes use which weapons?
From: [items, Categories](procedural/items.md#categories)
Answer: no dual wielding, the hand slots are for gloves. instead of two hand slots, let's do gloves and shoulders.

**I5. What limits permanent items?**
They work like consumables but never run out. Options: once per battle, a cooldown, or no limit.
From: [items, Categories](procedural/items.md#categories)
Answer: cooldown

**I6. Is there crafting?**
Your new item list has no materials or relics, but monsters still drop materials. We also need to define currency and shops.
From: [items, Categories](procedural/items.md#categories), [monsters, Species Schema](procedural/monsters.md#species-schema), [gameplay README, Still To Define](gameplay/README.md#still-to-define)
Answer: yes, most legendary items can only be crafted. the strongest ones unique to each class anyways.

## Exploration, NPCs and Quests

**E1. What is the core loop?**
What does a player do every few minutes, every hour and every session?
From: [gameplay README, Still To Define](gameplay/README.md#still-to-define)
Answer: I don't know what you mean.

**E2. When do monsters respawn, and do bosses ever come back?**
Options: on a timer, on leaving the area, or on world events.
From: [exploration, Monster Placement Rules](gameplay/exploration.md#monster-placement-rules), [monsters, Map Placement](procedural/monsters.md#map-placement)
Answer: timer, i'll let you decide. for paid players we can give them an item to reduce or increase this timer.

**E3. Is there fast travel or vehicles?**
From: [exploration, World Map](gameplay/exploration.md#world-map)
Answer: yes, for both. we'll have a world mount and celestial mount (a mount that can be summoned if the user has conquered their first level 40+ world)

**E4. What does the NPC feelings system track?**
Which actions change it, and what turns an NPC into a recruit or a boss? Do NPCs feel differently about each player, or about the world's owner only?
From: [npc, intro](procedural/npc.md#npc-generation)
Answer: I don't know yet, we'll look into something like Lord of the Rings nemesis system

**E5. Do we keep faction reputation alongside NPC feelings?**
From: [gameplay README, Still To Define](gameplay/README.md#still-to-define), [lore, Factions](procedural/lore.md#factions)
Answer: I don't know if we still need faction reputation to be honest.

**E6. When several players share a quest, who makes the choices?**
Options: first to finish, a vote, or the world's owner. Also, which quests are shared and which are per player?
From: [scenarios, Multiplayer](procedural/scenarios.md#multiplayer), [multiplayer, Open Questions](gameplay/multiplayer.md#open-questions)
Answer: only the owner of the world owns the quest, everyone else is just there to help or farm. I think we should increase drop rates to encourage users coming into help

## Paid Features

**M1. Is it a one-time purchase or a subscription?** (Conflict)
The combos doc says "paid for the game". The multiplayer doc says "VIP/paid tier". Pricing is also undecided.
From: [combos, intro](gameplay/combos.md#combo-system), [multiplayer, World Model](gameplay/multiplayer.md#world-model)
Answer: Partly. Both. A one-time purchase unlocks features, and a subscription has us host your world. Prices and what goes in each tier are still open.

**M2. Do we create a dedicated paywall doc?**
Paid benefits are spread over several files: cross combos, 5 deaths instead of 3, restoring deaths, switching party members anywhere, locking worlds, and better graphics with self hosting.
From: [combos, intro](gameplay/combos.md#combo-system), [party members, Core Rules](gameplay/party-members.md#core-rules), [README, Open Decisions](README.md#open-decisions)
Answer:

**M3. Are we comfortable with paid benefits that make players stronger?** (New)
Cross combos and extra deaths are gameplay advantages, not cosmetics. This matters more if there's PvP ([W12](#world-and-servers)).
From: [combos, Combo Types](gameplay/combos.md#combo-types), [party members, Core Rules](gameplay/party-members.md#core-rules)
Answer:

---

## Answered

Your `[update]` notes already settle these. **Applied** shows whether the older text around the note has been rewritten to match.

| Decision | Source | Applied |
|---|---|---|
| Maps are shared, and owned by a player | [exploration](gameplay/exploration.md#open-questions) | No |
| Dungeons are shared, not instanced | [exploration](gameplay/exploration.md#open-questions) | No |
| Joining a battle is based on range | [exploration](gameplay/exploration.md#open-questions) | No |
| Only elites and bosses scale with level | [exploration](gameplay/exploration.md#open-questions) | No |
| Battle caps: 3 players for regular monsters, 5 for elites, no limit for bosses | [multiplayer](gameplay/multiplayer.md#teams) | No |
| Monster stats lock when the battle starts | [combat](gameplay/combat.md#scaling-with-joiners) | No. [monsters](procedural/monsters.md#scaling-for-joiners) and [bosses](procedural/bosses.md#difficulty-scaling) still rescale mid-battle |
| Everyone in a battle gets EXP, with no contribution requirement | [combat](gameplay/combat.md#scaling-with-joiners) | No. [items](procedural/items.md#loot-tables), [bosses](procedural/bosses.md#difficulty-scaling) and [scenarios](procedural/scenarios.md#multiplayer) still require contribution |
| Six core stats, from 10 to 99 | [combat](gameplay/combat.md#stats-and-elements-tbd) | No. NPC and monster schemas use old stats |
| No hire cost and no rarity tiers for party members | [party members](gameplay/party-members.md#core-rules) | No. [npc](procedural/npc.md#mercenaries) still has both |
| Party members are always the main character's level | [party members](gameplay/party-members.md#core-rules) | No |
| Party members are a fixed set, 3 to 5 per world | [party members](gameplay/party-members.md#availability) | No. [npc](procedural/npc.md#mercenaries) still generates them |
| Gear belongs to the party slot, not the character | [party members](gameplay/party-members.md#open-questions) | No |
| No permadeath. A full team wipe revives at the nearest inn and uses one death | [party members](gameplay/party-members.md#core-rules) | No |
| Combos are a fixed set, never generated | [procedural combos](procedural/combos.md#tech-and-combo-generation) | No |
| Names are now "combo", "ultimate", "cross combo" and "cross ultimate" | [combos](gameplay/combos.md#combo-types) | No |
| Damage caps at 9999. Combos can break it, and ultimates can also hit multiple times | [combos](gameplay/combos.md#combo-types) | No |
| Cross combos are paid only, need no consent, and don't use the borrowed character's gauge or resources | [combos](gameplay/combos.md#multiplayer-considerations) | No |
| Combos are learned from items and by seeing others use them | [combos](gameplay/combos.md#multiplayer-considerations) | No |
| Each world has 1 to 3 optional superbosses | [bosses](procedural/bosses.md#boss-generation) | No |
| **W1.** Player-owned worlds are generated when needed. The shared world is a social lounge for players who have conquered their first world | [multiplayer](gameplay/multiplayer.md#world-model), [README](README.md#sekai-layer) | Yes |
| **W10.** Others can join only while the owner is playing, unless the owner subscribes and we host the world | [multiplayer](gameplay/multiplayer.md#world-model) | Yes |
| **C1.** Auto-battle with preset actions, plus classes. No Brave or Default commands | [combat](gameplay/combat.md#auto-battle) | Yes |
