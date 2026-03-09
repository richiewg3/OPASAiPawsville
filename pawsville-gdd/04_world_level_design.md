# 04 — World & Level Design

---

## World Map Overview

The Hearthland is a temperate region stretching from rolling southern farmlands to craggy northern highlands. The game world is laid out roughly along a south-to-north path, with each chapter pushing Finn and Barnaby further from home and deeper into danger.

```
                        ┌──────────────┐
                        │ VESPER'S KEEP │  (Chapter 8)
                        │  Northern     │
                        │  Coast        │
                        └──────┬───────┘
                               │
                     ┌─────────┴──────────┐
                     │  THORNMIRE SWAMP   │  (Chapter 7)
                     │  Dark wetlands     │
                     └─────────┬──────────┘
                               │
                    ┌──────────┴───────────┐
                    │  WINDHOLLOW HEIGHTS  │  (Chapter 6)
                    │  Highland plateau    │
                    └──────────┬───────────┘
                               │
                     ┌─────────┴──────────┐
                     │  GLIMMER CAVERNS   │  (Chapter 5)
                     │  Underground       │
                     └─────────┬──────────┘
                               │
                     ┌─────────┴──────────┐
                     │  RIVERBEND VILLAGE  │  (Chapter 4)
                     │  River valley       │
                     └─────────┬──────────┘
                               │
                    ┌──────────┴───────────┐
                    │  BRIARWOOD FOREST    │  (Chapter 3)
                    │  Dense woodland      │
                    └──────────┬───────────┘
                               │
                      ┌────────┴────────┐
                      │ MOSSHIDE CAVE   │  (Chapter 2)
                      │ Underground     │
                      └────────┬────────┘
                               │
                      ┌────────┴────────┐
                      │   PAWSVILLE     │  (Chapter 1)
                      │   Starting town │
                      └─────────────────┘
```

---

## AREA 1 — PAWSVILLE TOWN

**Theme:** Home. Safety. A cozy village where nothing bad has ever happened — until now.

**Visual Identity:** Warm, earthy tones. Green grass, brown-roofed cottages, flower gardens, a stone-paved town square. Bright and inviting. The sky is blue with fluffy clouds. The palette emphasizes warmth and comfort so its absence in later areas feels meaningful.

**Background Palettes:** Warm greens (grass, trees), warm browns (buildings, paths), sky blue, flower accents (reds, yellows).

**Layout — Four Quadrants:**
The town is a single large top-down map divided conceptually into four sections, connected by paths. The player can walk between them freely.

### Scene List

| Scene Name | Scene Type | Size (tiles) | Description |
|---|---|---|---|
| `pawsville_home` | Top Down | 20×18 | Finn's house interior. Bedroom (upper floor) and living room/kitchen (ground floor). Starting scene. |
| `pawsville_town_square` | Top Down | 32×32 | Central hub. Laurel's general store (northeast), paths to all four quadrants. Fountain in center. 2–3 wandering NPCs. |
| `pawsville_willowby` | Top Down | 20×18 | Mrs. Willowby's cottage interior. Broken window, overturned furniture (post-robbery state). |
| `pawsville_museum` | Top Down | 20×18 | Two rooms: main exhibit hall and Milo's back office. Display cases, old maps, newspaper clippings. Investigation puzzle here. |
| `pawsville_park` | Top Down | 32×18 | Public park with pond, benches, old stone wall at the back. Barnaby's scale found near pond. Path to wall-climb tutorial. |
| `pawsville_park_climb` | Platformer | 20×14 | Short platformer tutorial: climbing the old stone wall to a lookout point. One screen, simple jumps. |
| `pawsville_south` | Top Down | 20×18 | South end of town. Police barricade across forest road. Chief Bramble and one officer. Tommy (kid NPC) near old mill. |
| `pawsville_store` | Top Down | 14×14 | Interior of Laurel's general store. Shelves, counter, Laurel behind register. Optional dialogue. |

**Environmental Storytelling:**
- Finn's bedroom has a hand-drawn map on the wall, a compass on the nightstand, and an empty nest of blankets near the fire (Barnaby's bed).
- Mrs. Willowby's cottage shows signs of struggle — knocked-over flower pot, claw marks on the window sill (Pip scratched the frame trying to hold on).
- The park has an old memorial plaque by the pond: "For the dragons who chose to stay." Foreshadows Guardian Dragon lore.
- The museum has a faded painting of a glowing green dragon in the back room. Milo doesn't know what it is. The player will recognize it later as a Guardian Dragon.

**Secrets & Collectibles:**
| Collectible | Location | How to Find |
|---|---|---|
| Dragon Scale #1 | Finn's bedroom | Check the nightstand drawer |
| Dragon Scale #2 | Museum back room | Interact with the Guardian Dragon painting |
| Dragon Scale #3 | Park pond | Walk along the pond's edge to a hidden path |
| Heartfire Gem #1 | Pawsville store basement | Push a crate to reveal a hidden stairway (requires return visit after learning push mechanic) |

---

## AREA 2 — MOSSHIDE CAVE

**Theme:** First challenge. The threshold of adventure. Dark but not scary — the glowing moss gives it a sense of wonder.

**Visual Identity:** Dark stone walls with bright green bioluminescent moss. Dripping water. Underground pools that reflect the moss-light. Stalactites and stalagmites create natural platforming geometry. The palette shifts from Pawsville's warm tones to cool greens and dark grays — the player feels "underground."

**Background Palettes:** Dark gray/blue stone, bright green moss, teal water reflections, dark ground.

### Scene List

| Scene Name | Scene Type | Size (tiles) | Description |
|---|---|---|---|
| `mosshide_entrance` | Top Down | 14×14 | Short exterior scene. Old mill ruins, cave mouth. Transition point. |
| `mosshide_cave_1` | Platformer | 40×18 | First platformer room. Simple jumps, mossy ledges, first cave beetles. Teaches basic platforming and slingshot switch-hitting. |
| `mosshide_cave_2` | Platformer | 40×18 | Vertical climbing section. Ladder mechanics, falling stalactites as timed obstacles. First cave bats. |
| `mosshide_cave_3` | Platformer | 32×18 | Final room. Underground pool crossing (floating moss platforms), slingshot puzzle (hit three switches to open gate). Exit to forest. |
| `mosshide_exit` | Top Down | 14×14 | Forest clearing outside cave exit. Campfire glow visible ahead. Transition to Briarwood. |

**Environmental Storytelling:**
- Old mining cart tracks are visible but overgrown with moss — the cave was once a mine.
- A skeleton of a small animal (rendered tastefully as a few white pixels) near a dead end. Life exists down here, but it's harsh.
- Scratches on the cave wall near the exit — Barnaby passed through here ahead of Finn.

**Secrets & Collectibles:**
| Collectible | Location | How to Find |
|---|---|---|
| Dragon Scale #4 | Cave room 1 | Hidden behind a stalactite, requires slingshot to knock it loose |
| Dragon Scale #5 | Cave room 2 | At the top of an optional vertical climb above the main path |
| Dragon Scale #6 | Cave room 3 | Under a floating platform, requires precise jump |
| Heartfire Gem #2 | Cave room 2 | Hidden alcove behind a destructible wall (slingshot the cracked rock) |

---

## AREA 3 — BRIARWOOD FOREST

**Theme:** The wild beyond home. Dense, ancient, beautiful but untamed. The adventure truly begins here.

**Visual Identity:** Rich greens and deep browns. Massive trees with interlocking canopies that filter sunlight into dappled patches. The forest floor is thick with ferns and fallen leaves. Mist hangs low in the mornings. After the cave's cool palette, Briarwood brings back warmth but with a wilder, less safe feeling than Pawsville.

**Background Palettes:** Deep green canopy, warm brown trunks, golden dappled light, mossy ground.

### Scene List

| Scene Name | Scene Type | Size (tiles) | Description |
|---|---|---|---|
| `briarwood_campsite` | Top Down | 20×18 | Robber's campsite. Campfire, torn sack, scattered supplies. Grick is here. Boss arena after cutscene. |
| `briarwood_campsite_arena` | Top Down | 20×18 | Boss fight version of campsite. Trees around edges as environmental obstacles. Mud patches (slow zones). |
| `briarwood_reunion` | Top Down | 14×14 | Small clearing where Barnaby emerges. Cutscene-only scene. |
| `briarwood_path_1` | Top Down | 32×18 | Forest path heading north. Winding trail, first forest slimes, thorn sprite positions. Barnaby follows as companion. |
| `briarwood_path_2` | Top Down | 32×18 | Deeper forest. Thicker undergrowth, thorn walls that Barnaby can burn. Light environmental puzzles (push logs to cross gaps). |
| `briarwood_clearing` | Top Down | 20×18 | Northern edge of forest. River visible ahead. Broken bridge. Path leads east to ferry dock. |

**Environmental Storytelling:**
- At the campsite, Grick's "journal" (a series of crude drawings on bark) shows two stick figures, a dragon, and arrows pointing north. Vex planned the route; Grick drew it from memory.
- Deep in the forest, old stone markers with dragon carvings line the path — ancient boundary stones from when dragons and humans first agreed to share the land.
- Near the river, a fallen sign reads "Riverbend: 2 miles" with a hand-drawn fish. The world extends beyond what the player has seen.

**Secrets & Collectibles:**
| Collectible | Location | How to Find |
|---|---|---|
| Dragon Scale #7 | Campsite | Search Grick's scattered supplies after the boss fight |
| Dragon Scale #8 | Path 1 | Hidden path behind a large fern, only visible by watching for a gap in the tree line |
| Dragon Scale #9 | Path 2 | Burn a specific thorn wall with Barnaby to reveal a small alcove |
| Dragon Scale #10 | Clearing | Under the broken bridge, reachable by walking along the riverbank |
| Heartfire Gem #3 | Path 2 | Behind a push-log puzzle that requires pushing three logs in the correct sequence |

---

## AREA 4 — RIVERBEND VILLAGE

**Theme:** The wider world. A bigger, busier place than Pawsville — proof that this story is bigger than one town.

**Visual Identity:** Blue-gray river water dominates. Wooden docks and buildings. Fishing boats moored along the banks. Warm lantern light in windows. The palette mixes Pawsville's warm browns with river blues, creating a place that feels familiar but new. Sunset tones in outdoor scenes — the day is progressing.

**Background Palettes:** River blue, dock wood brown, warm lantern yellow, cool evening sky.

### Scene List

| Scene Name | Scene Type | Size (tiles) | Description |
|---|---|---|---|
| `riverbend_docks` | Top Down | 32×18 | Main village area. Docks, boats, Reedway's ferry (currently broken). NPCs: fishermen, dock workers, worried parents. |
| `riverbend_inn` | Top Down | 20×18 | Interior of the Riverside Inn. Nessa (innkeeper) behind bar. Notice board with missing dragon posters. |
| `riverbend_market` | Top Down | 20×18 | Open-air market stalls. Optional purchases: health berries, slingshot pellets. Flavor NPC dialogue about the Gilded Menagerie. |
| `riverbend_ferry_dock` | Top Down | 14×14 | Reedway's personal dock. Ferry moored (sabotaged). Cutscene trigger: Barnaby volunteers for the rapids. |
| `river_rapids_1` | Platformer | 40×18 | River rapids level. Barnaby swims and leaps between rocks. Fast current pushes left. River snappers leap from water. |
| `river_rapids_2` | Platformer | 40×18 | More intense rapids. Floating logs as moving platforms. Waterfall obstacle (must wall-cling to wet cliff face). |
| `river_rapids_3` | Platformer | 32×18 | Final stretch. Calmer water but tighter rock formations. Secure the ferry line at the mooring post. |
| `riverbend_ferry_ride` | Top Down | 14×14 | Cutscene scene. Finn, Barnaby, and Reedway on the repaired ferry heading upriver. Reedway gives Finn the lantern. |

**Environmental Storytelling:**
- The inn's notice board has "MISSING" posters for five different baby dragons from the area. Dates go back months.
- A fisherman mutters about seeing "strange lights" on the river at night — barge shipments to the Menagerie.
- At the market, a stall has a small Gilded Menagerie souvenir (a golden birdcage keychain). The show was here recently and people bought merchandise. Nobody suspected.

**Secrets & Collectibles:**
| Collectible | Location | How to Find |
|---|---|---|
| Dragon Scale #11 | Docks | Talk to a fisherman's kid hiding behind barrels — he found one in the water |
| Dragon Scale #12 | Inn | Interact with the notice board, then check behind the bar |
| Dragon Scale #13 | Rapids 1 | On a high rock shelf above the main path, requires precise wall-cling |
| Dragon Scale #14 | Rapids 2 | Inside the waterfall — swim behind the falling water |
| Dragon Scale #15 | Rapids 3 | At the very bottom of the screen in the final stretch, against the current |
| Heartfire Gem #4 | Market | Buy the golden birdcage keychain, then examine it in inventory — it contains a concealed Heartfire Gem |

---

## AREA 5 — GLIMMER CAVERNS

**Theme:** Beauty hiding darkness. The caverns are gorgeous — and they're also a dragon prison. The contrast is the point.

**Visual Identity:** The most colorful area in the game. Crystal deposits on every surface refract light into rainbows. Pools of crystal-clear water reflect the gems above. Pale purple, bright blue, glittering gold, and white crystal dominate. The holding chamber, by contrast, is dim, gray, and utilitarian — the beauty stripped away where Vesper's operation takes over.

**Background Palettes:** Crystal purple, gem blue, gold highlights, dark stone. Holding chamber: gray stone, iron, dim amber light.

### Scene List

| Scene Name | Scene Type | Size (tiles) | Description |
|---|---|---|---|
| `glimmer_entrance` | Top Down | 14×14 | Cavern mouth. Old mining equipment, rusted rail tracks leading down. Transition from river docks. |
| `glimmer_cavern_1` | Platformer | 40×18 | Crystal caves. Barnaby leads (fire breath lights dark sections, reveals hidden platforms). Crystal spiders drop from above. Moving crystal platforms on rail tracks. |
| `glimmer_cavern_2` | Platformer | 40×18 | Deeper caverns. Crystal light puzzles: Barnaby lights crystals to redirect beams and open doors. More complex platforming — crystal bridges that form and dissolve. |
| `glimmer_cavern_3` | Platformer | 32×18 | Descending shaft. Vertical level going down. Wall-cling heavy. Crystal spiders and bats increase. |
| `glimmer_holding_chamber` | Top Down | 20×18 | The cage room. Three cages with baby dragons. Gray, industrial. Evidence of Vesper's operation. Cutscene: free the dragons, learn about Vesper's Keep. |
| `glimmer_golem_arena` | Platformer | 32×24 | Boss arena. Large open cavern with crystal pillars. Crystal Golem fight. |
| `glimmer_collapse` | Platformer | 14×14 | Cutscene scene. Cave-in separates Finn and Barnaby. |
| `glimmer_escape_1` | Platformer | 40×18 | Finn's solo escape. Crumbling platforms, falling rocks, tight timing. Slingshot-triggered crystal bridges. |
| `glimmer_escape_2` | Platformer | 32×18 | Final escape. Vent shaft climbing upward. Debris falling around Finn. Emerges onto highland plateau. |

**Environmental Storytelling:**
- Old miner graffiti on the walls: "We dug too deep" and "She's beautiful down here." The miners found something wonderful and left it alone. Vesper found it and exploited it.
- The holding chamber has a manifest pinned to the wall listing dragon types, ages, and "heartfire yield estimates." Clinical, chilling.
- Near the golem, a carved stone plaque reads: "Guardian of the Deep. May none disturb what sleeps below." The miners respected this place. Vesper did not.

**Secrets & Collectibles:**
| Collectible | Location | How to Find |
|---|---|---|
| Dragon Scale #16 | Cavern 1 | Light a hidden alcove with Barnaby's fire to reveal it |
| Dragon Scale #17 | Cavern 2 | Complete an optional crystal-beam puzzle that opens a side chamber |
| Dragon Scale #18 | Cavern 3 | At the very bottom of the descent, in a small pool |
| Dragon Scale #19 | Escape 1 | On a crumbling platform that requires perfect timing to reach before it falls |
| Dragon Scale #20 | Holding chamber | In one of the emptied cages after freeing the dragons |
| Heartfire Gem #5 | Cavern 2 | Behind a crystal wall that requires redirecting three beams simultaneously — the hardest puzzle so far |
| Heartfire Gem #6 | Escape 2 | At the very top of the vent shaft, on a ledge that requires wall-jumping between two narrow walls |

---

## AREA 6 — WINDHOLLOW HEIGHTS

**Theme:** Open sky after underground depths. Freedom, hope, and the gathering of allies. The calm before the storm.

**Visual Identity:** Wide open skies, golden-green grass rippling in the wind, and massive stone windmills with slowly turning blades. Rope bridges connect plateaus. The palette is airy: sky blue, grass gold-green, windmill gray-brown, white clouds. Wind is visible through grass animation and particle effects (leaves, dandelion seeds). The sanctuary is warm and sheltered — stone walls, dragon perches, hay bales.

**Background Palettes:** Sky blue, golden-green grass, warm gray stone, white cloud/wind.

### Scene List

| Scene Name | Scene Type | Size (tiles) | Description |
|---|---|---|---|
| `windhollow_arrival` | Top Down | 20×18 | Highland plateau edge. Finn emerges from cave exit. Windmills visible on the horizon. Path leads to sanctuary. |
| `windhollow_sanctuary` | Top Down | 32×32 | The Dragon Sanctuary. Stone buildings, dragon perches, rescued baby dragons roaming. Ember, Flint, and Barnaby (reunited). Key story scene. |
| `windhollow_overlook` | Top Down | 14×14 | Hilltop with a view of Thornmire Swamp in the distance. Cutscene: Vesper's threatening letter arrives. Finn and Barnaby's quiet moment before the swamp. |
| `windmill_gauntlet_1` | Platformer | 40×18 | Windmill exterior. Blade-dodging, wind-gust mechanics (pushback, updrafts). Slingshot to jam gears and stop blades temporarily. Gale Hawks swoop. |
| `windmill_gauntlet_2` | Platformer | 40×18 | Windmill interiors and rope bridge crossings. Thorn sprites on platforms, timed wind gusts that push the player off bridges. |
| `windmill_gauntlet_3` | Platformer | 32×18 | Final windmill. Gale Hawk mini-boss encounter: a large hawk that creates wind gusts and swoops. Finn must time slingshot shots between gusts. |
| `windmill_barnaby_glide` | Platformer | 40×18 | Barnaby solo glide section. Updraft columns carry Barnaby across a wide chasm. Floating platforms, drifting debris. Reach a lever to open the way for Finn. |
| `windhollow_exit` | Top Down | 14×14 | Northern plateau edge. Overlook into Thornmire. Transition scene. |

**Environmental Storytelling:**
- The sanctuary has drawings on the walls made by children who visited — happy dragons, smiling families. A reminder of what's at stake.
- Ember's office has a cork board covered in red string connecting notes, newspaper clippings, and a map of Gilded Menagerie sightings. She's been tracking them.
- The windmills have dragon-shaped weather vanes — the region honors its dragon heritage.

**Secrets & Collectibles:**
| Collectible | Location | How to Find |
|---|---|---|
| Dragon Scale #21 | Sanctuary | Talk to every rescued dragon — one gives you a scale as thanks |
| Dragon Scale #22 | Gauntlet 1 | Ride a windmill blade around to the back of the windmill (requires timing) |
| Dragon Scale #23 | Gauntlet 2 | Under a rope bridge, reachable by intentionally dropping and wall-clinging |
| Dragon Scale #24 | Barnaby glide section | On a far-flung floating platform off the main path |
| Dragon Scale #25 | Gauntlet 3 | Defeat the Gale Hawk mini-boss without taking damage |
| Heartfire Gem #7 | Sanctuary | Ember gives you one after you tell her about the cavern dragons — it was recovered from a previous Menagerie raid |
| Heartfire Gem #8 | Gauntlet 2 | Hidden inside a windmill, accessible by jamming gears in a specific non-obvious sequence |

---

## AREA 7 — THORNMIRE SWAMP

**Theme:** Isolation. Fear. The darkest point of the journey, where Barnaby faces his greatest challenge alone.

**Visual Identity:** Dark, muted, oppressive. Murky green-brown water, gnarled black trees, thick fog that limits visibility. Will-o'-wisps provide the only color — pale blue drifting lights. The palette is the darkest in the game: swamp greens, muddy browns, foggy grays. Sorrel's houseboat is a warm pocket of amber lantern light in the darkness — a deliberate contrast.

**Background Palettes:** Murky green, dark brown-black trees, foggy gray, amber (Sorrel's area only).

### Scene List

| Scene Name | Scene Type | Size (tiles) | Description |
|---|---|---|---|
| `thornmire_entrance` | Top Down | 20×18 | Swamp edge. Trees close in. Fog rolls across the screen. Finn and Barnaby enter together. Ambush scene: Gray Wardens attack, Finn is captured. |
| `thornmire_path_1` | Top Down | 32×18 | Barnaby solo. Winding swamp path through knee-deep water. Bog frogs in murky pools. Will-o'-wisps drift across the path. Gray Warden patrols to avoid. |
| `thornmire_path_2` | Top Down | 32×18 | Deeper swamp. Denser fog, harder enemy placement. Requires Barnaby's fire to light the way and burn through root barriers. |
| `thornmire_sorrel` | Top Down | 20×18 | Old Sorrel's houseboat. Interior: cluttered with books, jars, dried herbs, and dragon artifacts. Warm amber light. Key story scene: Barnaby learns he is a Guardian Dragon. |
| `thornmire_bog` | Platformer | 40×18 | Swamp platformer. Barnaby leaps between solid ground patches in the bog. Sinking mud platforms, falling branches, bog frogs. |
| `thornmire_bog_shade_arena` | Platformer | 32×24 | Boss arena. Flooded clearing with raised stone platforms. The Bog Shade rises from the water. |
| `thornmire_exit` | Top Down | 14×14 | Swamp edge. Vesper's Keep visible in the distance — a dark silhouette against a pale sky. |
| `vesper_keep_cell` | Top Down | 14×14 | Brief interlude: Finn's prison cell. Adjacent to another cell with a captive dragon. Dialogue scene + escape setup. |

**Environmental Storytelling:**
- Barnaby's fire illuminates old dragon bones half-submerged in the mud. Dragons have lived — and died — in this swamp for centuries.
- Sorrel's houseboat has a portrait of a younger Sorrel standing beside a massive green dragon. She was a dragon keeper in her youth.
- Near the exit, broken Gilded Menagerie crates are half-sunk in the mud. Vesper's operation leaves waste everywhere.

**Secrets & Collectibles:**
| Collectible | Location | How to Find |
|---|---|---|
| Dragon Scale #26 | Path 1 | Hidden under a raised root, requires crouching through a narrow passage |
| Dragon Scale #27 | Path 2 | Light all four root barriers (not just the required ones) to reveal a hidden alcove |
| Dragon Scale #28 | Sorrel's houseboat | Sorrel gives it to you if you find her missing toad (he's hiding in a jar) |
| Dragon Scale #29 | Bog platformer | On a sinking platform that requires immediately jumping from it — no hesitation |
| Dragon Scale #30 | Exit | Behind one of the broken Menagerie crates, push it aside |
| Heartfire Gem #9 | Sorrel's houseboat | Sorrel gives it to Barnaby after revealing his Guardian nature — she kept it for "the next one" |
| Heartfire Gem #10 | Bog platformer | Deep in an optional side area — a sunken stone chamber accessible by diving through murky water |

---

## AREA 8 — VESPER'S KEEP

**Theme:** The end. Confrontation. Everything built toward this — the friendship, the courage, the truth about Barnaby. This is where it all resolves.

**Visual Identity:** Grand but decaying. The Keep is an old stone fortress on the northern coast, extended with gilded additions — golden bird-cage motifs on iron gates, crystal chandeliers in crumbling stone halls. The Menagerie tent is attached to the Keep's courtyard — a gaudy circus tent in gold and crimson next to grim gray stone. The contrast between the gilded surface and the dark purpose is the visual thesis of the area. Interior palettes shift from cold gray stone to oppressive gold-and-crimson to the bright, sickly glow of the Extractor in the final room.

**Background Palettes:** Gray stone, gold/crimson (menagerie areas), sickly violet (Extractor room), warm relief tones (post-battle).

### Scene List

| Scene Name | Scene Type | Size (tiles) | Description |
|---|---|---|---|
| `keep_cell_escape` | Top Down | 20×18 | Finn escapes his cell. Stealth section: avoid Gray Warden patrols. Push crates, use slingshot to create distractions. |
| `keep_lower_halls` | Top Down | 32×18 | Storage rooms and corridors. Finn retrieves his confiscated gear. Gray Wardens patrol. |
| `keep_rooftop` | Platformer | 40×18 | Finn climbs through scaffolding and across rooftops. Vertically-oriented. Wind on the coast adds push mechanics. Heartfire Sentries patrol. |
| `keep_drainage` | Platformer | 40×18 | Barnaby's infiltration. Flooded tunnels, climbing wet walls, burning through grates. Swimming sections. |
| `keep_menagerie` | Top Down | 32×18 | The grand menagerie hall. Dozens of gilded cages line the walls. Captured baby dragons inside. Pip is here. Barnaby opens cages. |
| `keep_courtyard` | Top Down | 20×18 | Open courtyard between the menagerie and the main Keep. Vex boss fight, then Grick & Vex rematch boss fight. |
| `keep_grand_hall` | Top Down | 20×18 | Vesper's throne room. Ornate but cold. Cutscene: Vesper's confrontation and plea. Transition to final boss. |
| `keep_extractor_room` | Platformer | 40×24 | Final boss arena. Massive room dominated by the Heartfire Extractor — a crystal-and-metal machine. Multi-platform layout for the dual-character fight. Four power conduits in corners. Center platform with the Extractor core. |
| `keep_aftermath` | Top Down | 20×18 | Post-battle scene. Extractor destroyed. Vesper defeated. Dragons freed. Rescue party arrives. |
| `pawsville_ending` | Top Down | 32×32 | Return to Pawsville. Celebration. Reunion with Laurel and Mrs. Willowby. Pip and Barnaby reunited with their people. |
| `ending_finn_room` | Top Down | 20×18 | Final scene. Finn's bedroom. Map on wall (now extended), compass on nightstand. Normal/true ending divergence here. |

**Environmental Storytelling:**
- Vesper's private study (optional room in `keep_lower_halls`) contains her journal. Entries spanning twenty years chart her descent from curiosity to obsession. The earliest entries are brilliant and hopeful. The recent ones are desperate and cold.
- The menagerie cages have name tags — Vesper gave each captured dragon a number, not a name. The dehumanization (de-dragon-ization) is deliberate and chilling.
- The Extractor room has failed prototypes on the walls — earlier, cruder versions. Vesper has been perfecting this for years.
- After the battle, sunlight breaks through the Keep's high windows for the first time — the crystal that blocked it has shattered.

**Secrets & Collectibles:**
| Collectible | Location | How to Find |
|---|---|---|
| Dragon Scale #31 | Cell escape | Check the adjacent cell after the captive dragon leaves |
| Dragon Scale #32 | Lower halls | In Vesper's study, on the bookshelf |
| Dragon Scale #33 | Rooftop | On a distant ledge, requires dashing across a gap |
| Dragon Scale #34 | Drainage | In a flooded side tunnel, underwater |
| Dragon Scale #35 | Menagerie | Behind the last cage in the row |
| Heartfire Gem #11 | Lower halls | In a locked chest in Vesper's study — requires finding a key hidden in the cell block |
| Heartfire Gem #12 | Extractor room | Visible on a high platform above the Extractor — reachable only after the boss fight, by using the destroyed Extractor as a stepping stone. Final gem. |

---

## Collectible Summary

| Collectible Type | Total Count | Purpose |
|---|---|---|
| Dragon Scales | 35 | In-game currency for health berries, slingshot upgrades, and cosmetic unlocks at shops |
| Heartfire Gems | 12 | True ending unlock — all 12 required. One or two in every major area. Most require exploration or puzzle-solving beyond the critical path. |

---

## World Design Principles

1. **Every area teaches before it tests.** New mechanics are introduced in safe contexts before appearing in dangerous ones. The park wall teaches climbing before Mosshide Cave requires it. Barnaby's fire is used for light before it's needed in combat.

2. **The world gets darker as you go north.** Pawsville is bright and warm. The forest is wild. The caverns are beautiful but treacherous. The swamp is dark and lonely. The Keep is cold and oppressive. The emotional journey mirrors the geographic one.

3. **Every area has a reason to exist in the story.** No level is just "a forest level" or "a cave level." Each place serves the narrative: Mosshide Cave is the threshold, Briarwood is where partnership begins, Riverbend is where the stakes grow, the Caverns are where truth is uncovered, Windhollow is where hope gathers, Thornmire is where Barnaby is tested, and the Keep is where everything resolves.

4. **Secrets reward curiosity, never punish it.** Collectibles are hidden along optional paths, behind environmental puzzles, and in narrative-rich locations. The player is never required to find them, but finding them enriches the experience. Heartfire Gems — required for the true ending — are the hardest to find but always discoverable through attentive play.

5. **Respect the actor budget.** No scene places more than 20 actors. No viewport shows more than 10 simultaneously. Enemy and NPC counts per scene are planned with this limit in mind (see 11_gbstudio_project_structure.md for per-scene budgets).
