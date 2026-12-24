# Engine Advice from Gemini

The W5 prompt and Gemini's answer, copied unchanged. It was written before we chose to launch in browsers, so its Godot recommendation assumes a PC and phone app.

**W5. Godot or Unity?**
We have to pick one, or we'd build the app twice. You're asking Gemini for a second opinion first.
Suggestion: build the battle prototype in Godot, and move to Unity only if it falls short on phones, performance or tools.
Affects: [architecture](architecture.md#client-engine)

Fill in the four lines under THE TEAM, then copy the whole box into Gemini:

```
I'm choosing a game engine and need one recommendation: Godot or Unity.
Use current information and link your sources, especially for pricing,
licensing and phone support.

THE TEAM
- Number of people: 1
- Languages and engines we know: i'm a software engineer using AI, don't worry about the tech barriers for languages; i've not worked with any engines before
- Budget: 0
- Target date for a playable battle prototype: asap
- We build much of the code with AI coding assistants.

THE GAME
- A multiplayer RPG with 2D pixel art seen from above and modern lighting
  (like Sea of Stars or the Final Fantasy VI Pixel Remaster).
- Runs on PC first, then iPhone and Android.
- Active-time battles happen directly on the map. Up to 5 players with 3
  characters each, so 15 characters plus monsters and effects on screen.
- Combos layer weapon animations over recolored background effects.
- Worlds are generated from a seed, in 10 themes.
- Lots of menus: inventory, crafting, skills, chat, trading, shop.

THE TECHNOLOGY
- The engine is only for the player's app. The rules, battles and world
  generation run in a separate Rust server.
- The app connects to one online gateway, written in Elixir.
- Players who buy the game host their own world, so the Rust server must
  be bundled inside the app on PC and, if possible, on phones.
- A separate modded mode allows mods and offline play.
- Payments happen on our website where possible.

PLEASE GIVE ME
1. A table comparing Godot and Unity on: 2D pixel art and lighting, phone
   performance, bundling and calling Rust on each platform, networking with
   a custom server, menus, mod support, AI coding assistant support, hiring,
   total cost, and licensing risk.
2. The biggest risk of each engine for this specific game.
3. One clear recommendation, and what would change your mind.
4. A one-week test I can run to prove or disprove your recommendation.

Tell me when you're unsure instead of guessing.
```

Gemini's answer (paste it here):

Answer:

My recommendation is Godot for your first playable battle prototype and solo AI-assisted build—with one major architectural caveat about hosting a Rust server on phones.First, a quick reality check on the phone-hosting requirement: on iOS, apps cannot reliably keep a separate background server/daemon alive once suspended (), and spawning external binaries is not how mobile sandboxes are designed. On PC, bundling a Rust server binary (or sidecar) is straightforward; on iOS/Android, your realistic path is compiling your Rust simulation core as a native library linked in-process (via FFI) for local/offline play, while keeping multiplayer authority on a server.1. Godot vs. Unity ComparisonDimensionGodotUnity2D pixel art & lightingNative 2D pipeline with CanvasModulate, PointLight2D, LightOccluder2D, and CanvasTexture normal maps; straightforward Nearest filtering ().Mature 2D URP lighting + Pixel Perfect Camera (grid snapping, reference resolution, render-texture upscaling) ().Phone performanceLightweight 2D runtime, though Android GPU driver quirks and Vulkan/mobile edge cases still need real-device testing ().Battle-tested mobile pipelines and profiling tools for 15+ characters, VFX, and menus on iOS/Android.Bundling & calling Rustgodot-rust (gdext) exposes Rust to Godot, but mobile (Android/iOS) support is historically experimental/less documented than desktop ().Native C-ABI plugins (cdylib/static libs) work on desktop and mobile; you'll own the FFI/marshal layer and platform build glue.Networking (custom server)Cleanly supports custom sockets/WebSockets/protocols to your Elixir gateway; engine has no opinion on your Rust authority.Same—standard .NET sockets/WebSockets/native plugins work well, with large ecosystem examples.MenusScene-based Control UI is fast to iterate for inventories, crafting, chat, and shops.uGUI / UI Toolkit both work; UI Toolkit has a steeper learning curve for AI-generated layouts.Mod supportUnsure / verify exact packaging: PCK/external asset loading is flexible, though sandboxing untrusted code still requires care.Mature AssetBundle/Addressables workflows, though scripting mods on mobile/stores face platform restrictions.AI coding assistant supportStrong for GDScript and small scene scripts; smaller training/example surface than C# for niche gdext internals.Largest C# and Unity example corpus; AI tools usually nail boilerplate fast, though editor/version drift happens.HiringSmaller pool of senior commercial Godot engineers (growing fast) ().Larger pool of experienced 2D/mobile Unity engineers.Total cost$0 (MIT license; no seats, royalties, or revenue thresholds) ().$0 on Personal up to $200K revenue/funding; Pro is $2,310/yr (or $210/mo) per seat above that ().Licensing riskVery low—permissive MIT notice/attribution requirements ().Low-to-moderate—no per-install Runtime Fee (cancelled Sept 2024), but seat/tier rules and price hikes apply ().Key Sources (Pricing, Licensing, Mobile & Rust)Godot license & MIT terms: Godot License ()Unity plans & pricing: Unity Products & Pricing () and Unity Pricing 2026 Breakdown ()Godot 2026 mobile stability & plugins: Godot Mobile Update (April 2026) ()Godot Rust bindings & mobile status: godot-rust/gdext () and Android Support Issue #470 ()Unity 6 URP 2D Pixel Perfect & lighting: Unity URP 2D Docs () and Pixel Perfect Camera Reference ()2. Biggest Risk of Each Engine for Your GameGodot’s biggest risk: Mobile + Rust FFI/packaging friction when you move from PC to iPhone/Android (). Because you have zero prior engine experience, debugging a broken Android/iOS gdext build or GPU driver edge case can stall your solo velocity ().Unity’s biggest risk: Scope/complexity drag and future seat cost (). For a solo dev racing to a battle prototype with AI, Unity’s render-pipeline/package surface area can slow early iteration, and crossing $200K in revenue/funding turns on per-seat Pro costs ().3. Clear Recommendation — and What Would Change My MindStick with Godot for your first playable battle prototype because your budget is $0, your 2D RPG/UI loop is a natural fit, and you want zero licensing overhead while validating gameplay (). Keep your Rust simulation crate decoupled from engine bindings so the client only consumes snapshots/commands.What would change my mind to Unity:Your 1-week mobile + Rust spike fails to build/run cleanly on a real Android/iOS device in Godot ().You decide to raise >$200K or hire contractors soon and value C#/Unity ecosystem familiarity over MIT simplicity ().You hit lighting/shader/batching limits with 15+ combatants, combo overlays, and dynamic lights that you can’t solve cleanly in Godot’s 2D pipeline ().4. One-Week Prove-or-Disprove TestDays 1–2 (Contract + Headless Rust): Define a minimal versioned state/event schema between Rust and the client (15 actors, positions, HP, combo FX IDs, seed theme).Days 3–4 (Battle Slice in Godot): Render a seeded tilemap, CanvasModulate + a few PointLight2D sources, 15 animated sprites, layered weapon + recolored FX combos, and one basic menu ().Day 5 (Elixir Gateway Loop): Connect the client through your Elixir gateway to a local Rust server instance for movement/attack round-trips.Days 6–7 (Mobile + Rust Gate): Attempt an export to one physical phone (Android first if you don’t have a Mac signing setup) calling your Rust core—disproof criterion: if packaging/FFI takes >2 days of un解/blocker debugging, switch the spike to Unity.
