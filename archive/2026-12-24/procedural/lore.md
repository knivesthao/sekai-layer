# Lore Generation

Lore is generated as a **timeline of events** and then summarized as myths, so history stays consistent with the world.
[update]why don't we prepulate this from a predefined bank so we're operating under permutation instead of infinite precodure. we'll just use procedure to generate all the different options first so that's preset, but the once we build the world we only go off of what is available to generate from. We can craft some stories that are similar and based on the real world or other works of fiction, such as murim, jiang hu, super heroes, etc. [/update]
## Pipeline

1. **Cosmology**: how the world began.
2. **Pantheon / powers**: [update]change to conflict: each world is set in a traditional good vs bad world. In each world there is always one final boss, they control 2-4 sub final bosses that must be defeated before the final boss is revealed. Each sub boss controls 2-4 bosses which must be defeated before that final boss is revealed. bosses are scattered throughout the world. discovery is not linear. bosses can be predetermined on generation. OR the lore can change according to the users actions, and it is possible that a recruited character OR NPC can be come the boss, sub final boss, or final boss. The theme of betrayal or deception is possible. [/update]
3. **Cultures**: 3 to 6, each tied to regions.
4. **Eras**: 3 to 6 eras, each ended by a defining event.
5. **Factions**: current organizations and their goals.
6. **Conflicts**: tensions between factions that scenarios will use.
7. **Artifacts and sites**: leave behind relics and ruins that the world layer can reference.

## Cosmology Seeds

Pick one origin and one flaw.

| Origin | Flaw |
|---|---|
| Sung into being | The song is fading |
| Corpse of a titan | The titan is stirring |
| Dream of a sleeper | The sleeper is waking |
| Machine-made | The makers left no manual |
| Shattered from a prior world | Fragments still leak through |

## Powers

```yaml
power:
  name: "Veyra, the Tide-Mother"
  domain: [sea, memory]
  attitude: [distant, wounded]     # how she treats mortals
  state: sleeping                  # active | sleeping | dead | corrupted | forgotten
  symbol: spiral_shell
```

Domains are drawn without repeats: war, sea, harvest, death, craft, trickery, storms, knowledge, hearth, sky, memory, plague.

## Cultures and Naming

Each culture has a phoneme set and name patterns.

```yaml
culture:
  id: tahl
  region_tags: [desert, coast]
  values: [hospitality, debt, stargazing]
  taboos: [burying the dead underground]
  phonemes:
    onset: [t, k, sh, r, d]
    vowel: [a, e, ah, ai]
    coda: [l, n, sk, "", ""]
  name_patterns:
    person: "{syl}{syl} {syl}{syl}{syl}"   # given + family
    place:  "{syl}{syl}{coda}"
  naming_rule: "family name is the mother's trade"
```

Syllable = `onset + vowel + coda`. Generate 2 or 3 syllables, reject collisions and awkward clusters.

## Eras

Each era is a template with filled slots.

| Era type | Template |
|---|---|
| Golden age | `{culture}` united under `{ruler_title}` and built `{wonder}` |
| Cataclysm | `{disaster}` struck `{region}`, ending `{culture}` dominance |
| Dark age | `{power}` fell silent; `{threat}` spread unchecked |
| Conquest | `{faction}` subdued `{region_list}` through `{method}` |
| Schism | `{faith}` split over `{doctrine_question}` |

Each event adds **tags and leftovers**: a cataclysm adds `ruined` regions and a relic; a schism adds two rival factions.

## Factions

```yaml
faction:
  name: "The Pale Ledger"
  type: guild            # guild | order | cult | crown | clan | company
  goal: control_trade_routes
  method: [debt, blackmail]
  strength: 6            # 1..10
  attitude_to_player: neutral
  secret: founded_by_a_dead_god
  rivals: [order_of_embers]
```

## Conflict Generator

Pair factions and roll a tension:

`resource dispute | ideology | old betrayal | succession | stolen relic | prophecy`

Each conflict has **stakes** and **escalation stages** that can advance during play.

## Myth Layer

Generate **unreliable** tellings: each culture retells an event with a bias (flattering, fearful, politicized). Keep the true version separate so the player can piece it together.

```yaml
event: fall_of_the_sun_court
truth: "The queen traded the sun's name for her son's life."
tellings:
  tahl: "The sun court was punished for arrogance."
  korun: "A traitor stole the sun."
```

## Techs and Combos in Lore

Cultures and factions have **signature tech tags** and may be credited with discovering a combo ([combos.md](combos.md)), so a combo's name and teacher come from the world's history. Legendary items and bosses can carry named combos that tie into eras and events. This makes learning a combo a way to learn the lore.
