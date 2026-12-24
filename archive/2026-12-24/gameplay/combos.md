# Combo System

Characters can combine attacks. A combo can include **characters from other players' teams**, so cooperation is rewarded.[update]a player can ONLY combo with another player's character IF they paid for the game. This is our paywall. We might want to make a paywall section.[/update]

## Concept

Each character has techs. Certain pairs (or trios) of techs **link** into a stronger joint attack. The combo needs participants to be able to act together, and the player controlling each involved character takes part.

## Combo Types

| Type | Participants | Notes |
|---|---|---|
| Single tech | 1 | normal ability |
| Double combo | 2 | two characters, same team or different players |
| Triple combo | 3 | rare, high cost, strong | [update]Rename Double combo to just combo, and triple combo to ultimate. Rules: No attack can break the 9999 damage cap, double combos can break it, ultimate combos can break the damage cap and hit multiple times.[/update]
| Cross-team combo | 2 or 3 from different players | the headline multiplayer feature |
[update]Only paid players can combo with another player's character. Also, the player only needs to wait on their team's ATB to be filled. They can combo with a character from another team anytime, also it does not consume the outside party member's resources. A cross-team combo is called cross combo or cross ultimate. However they are also not the same as ultimates or combos. 

Any kind of cross combo or cross ultimate combo always involves the player's main character, and a short quick action from a character from another team. This is to prevent animation lockup. Ultimates or combos can have longer animation sequences.

[/update]
## How Combos Are Defined

A combo is a rule over **tech tags**, not a hard-coded pair. This lets procedural generation create new combos.

```yaml
combo:
  id: c012
  name: "Frostfire Cross"
  requires:
    - {tech_tag: fire, role: caster}
    - {tech_tag: ice,  role: caster}
  shape: circle
  effect: "Heavy damage, applies Brittle"
  cost: {a: 3, b: 3}       # each participant pays
  tier: 2
  cross_team_bonus: 1.2
```

Generator rule: for each pair of tech tags, roll whether a combo exists, a name from a template, an effect from the two tags, and a power derived from the tier budget.

## Triggering a Combo

**Decided:** there is **no random chance**. If **two or more characters have their ATB gauge filled**, a combo can be activated. It consumes the filled gauges of the participants.

**Principle:** keep the combo system simple.

> **TODO: simplify the combo system.** The sections above and below were written before this decision and are more complex than needed (tiers, cross-team bonus, costs, invite and queue models). Revisit this file and [`../procedural/combos.md`](../procedural/combos.md), keep what survives the "simple" rule, and cut the rest. Open: which combo you get from a given pair of characters, whether any ready characters can combo, and how cross-team consent works.

Earlier options considered (superseded, kept for reference):
1. **Invite model.** A player starts a combo and picks a partner. The partner's player gets a short prompt and accepts within a time limit. [update]No, no need for an invite. However there is an order of turn. The player must wait until that character is finished with their current action before they can participate on the combo. Attacks and techs can be queued up so they wait on one action to be finished before the next happens.[/update]
2. **Ready model.** A combo becomes available when all participants' gauges are full, and any participant can fire it. [update]This is only true for combos on the players team. paid users get the benefit of comboing with a character from another team at any time, it does not use the character from the other team's resources[/update]
3. **Queue model.** A player queues a combo, and it fires when the partner's gauge fills.[update]in the case that a character from another team is needed for the combo, this queued action needs to wait until that character is free. Their ATB does not need to be filled up, they can be used at any time. this does not affect the ATB of the character, does not make it ready or reset it. teams otherwise operate independent of each other.[/update]

Leaning toward **ready** for combos within one team (simple) and **invite** for cross-team (needs consent). A combo consumes the gauges of all participants.

## Multiplayer Considerations

- **Consent.** Players choose whether others can combo with their characters (open, friends only, off).[update]no, we want to encourage multiplayer, no need to wait.[/update]
- **Latency and turns.** The partner's action must resolve cleanly, with a timeout fallback so no one stalls a battle.
- **Cost fairness.** Each participant pays their own cost, and the bonus is shared.[update]using a character from another team does not cost that character, this is a paid benefit[/update]
- **Discovery.** Combos are learned by use, by items, or by seeing others do them.[update]I don't know what learn by use is, but for now let's have them learn by items and seeing others use it.[/update]

## Procedural Hooks
[update]Let's focus on this a bit more, mercenaries are set in a way.[/update]
- **Techs get tags** at generation time (see [`../procedural/items.md`](../procedural/items.md) for affixes, [`../procedural/npc.md`](../procedural/npc.md) for companions).
- **Combos are generated per world seed**, so each world has its own set to discover.
- Lore can attach **named combos** to cultures, factions or legendary items.
