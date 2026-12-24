# Prototypes

The game broken into parts we can build and test on their own **(proposed)**. Each one answers a question. If the answer is no, we change the design before building more.

| # | Part | Build | Passes when |
|---|---|---|---|
| 1 | **Battle** | one team of 3 against one monster group, with gauges, skills, status effects and auto-battle | fights are fun, and a new player understands them without help |
| 2 | **Combos** | 2 weapons and 2 elements, with a combo and an ultimate | mixing weapon motions and element effects looks good |
| 3 | **Exploration** | one small map with visible monsters and map advantage | battles start and end smoothly in place |
| 4 | **Progression** | levels, 3 classes, gear, identifying and crafting | players want one more fight for the next upgrade |
| 5 | **Generation** | small Murim worlds from a small bank | the same seed gives the same world, and every world can be finished |
| 6 | **Story** | one scenario, 5 NPCs, one recruit, one lieutenant | players care who the NPCs are |
| 7 | **Multiplayer** | a second player joins a world and a battle, then cross combos | it stays smooth on a normal phone connection |
| 8 | **Online and paid** | accounts, hosting, abandoned worlds, shop | cost per free player is known |

- **1 and 2 come first.** They're the heart of the game, prove that Phaser is fast enough on phones, and help settle the art (A1).
- 4, 5 and 6 can be built in any order. 7 needs 1 and 3. 8 needs 7.
- Parts 1 to 6 need only the browser game and the Rust world server, both on your own computer. The server decides everything from the start, which lets us test the rules automatically and makes part 7 much easier ([build order](../architecture.md#build-order-proposed)).

After part 6, joining the pieces gives a one-hour playable slice of a Murim world.
