# 11 — GB Studio Project Structure

---

## GB Studio Version

**GB Studio 4.x** — GBC Color Only workflow.

---

## Scene List with Type Labels and Actor Budgets

Every scene in the game is listed below with its GB Studio scene type, dimensions, estimated actor count, and notes on actor visibility in the viewport. The hard actor limit is **20 per scene**. The safe viewport visibility limit is **10 actors in the 160×144 viewport at any time**.

### Chapter 1 — Pawsville

| Scene Name | Scene Type | Size (tiles) | Total Actors | Max Visible | Notes |
|---|---|---|---|---|---|
| `pawsville_home` | Top Down 2D | 20×18 | 4 | 3 | Finn (player), Laurel, compass (item actor), satchel (item actor) |
| `pawsville_town_square` | Top Down 2D | 32×32 | 12 | 8 | Finn, 3 wandering NPCs, store door trigger, museum door trigger, park path trigger, south path trigger, fountain (decorative actor), 3 ambient actors (butterflies, etc.) |
| `pawsville_willowby` | Top Down 2D | 20×18 | 5 | 4 | Finn, Mrs. Willowby, broken window actor, cloth scrap (item), vase fragments (decorative) |
| `pawsville_museum` | Top Down 2D | 20×18 | 6 | 5 | Finn, Milo, newspaper (item), painting (interactive), display case (interactive), door trigger |
| `pawsville_park` | Top Down 2D | 32×18 | 7 | 6 | Finn, scale on ground (item), 2 NPC kids, pond (animated tile actor), bench (interactive), wall climb trigger |
| `pawsville_park_climb` | Platformer | 20×14 | 4 | 4 | Finn, 2 decorative birds, scale (collectible) |
| `pawsville_south` | Top Down 2D | 20×18 | 6 | 5 | Finn, Chief Bramble, police officer, Tommy, barricade (solid actor), cave path trigger |
| `pawsville_store` | Top Down 2D | 14×14 | 4 | 4 | Finn, Laurel (shopkeeper), shelf items (2 interactive actors for shop) |

### Chapter 2 — Mosshide Cave

| Scene Name | Scene Type | Size (tiles) | Total Actors | Max Visible | Notes |
|---|---|---|---|---|---|
| `mosshide_entrance` | Top Down 2D | 14×14 | 3 | 3 | Finn, old mill ruin (decorative), cave mouth trigger |
| `mosshide_cave_1` | Platformer | 40×18 | 10 | 7 | Finn, 4 cave beetles, 2 crystal switches, 1 gate actor, 1 scale (collectible), 1 checkpoint lantern |
| `mosshide_cave_2` | Platformer | 40×18 | 11 | 7 | Finn, 3 cave bats, 2 ladder actors, 1 falling stalactite, 1 gem (Heartfire #2), 1 scale, 1 checkpoint, 1 cracked wall |
| `mosshide_cave_3` | Platformer | 32×18 | 9 | 7 | Finn, 3 floating platforms (moving actors), 3 crystal switches, 1 gate, 1 scale |
| `mosshide_exit` | Top Down 2D | 14×14 | 2 | 2 | Finn, campfire glow trigger |

### Chapter 3 — Briarwood Forest

| Scene Name | Scene Type | Size (tiles) | Total Actors | Max Visible | Notes |
|---|---|---|---|---|---|
| `briarwood_campsite` | Top Down 2D | 20×18 | 5 | 4 | Finn, Grick, campfire (animated), torn sack, scale (post-boss) |
| `briarwood_campsite_arena` | Top Down 2D | 20×18 | 8 | 6 | Finn, Grick (boss), 2 mud patches (hazard actors), 3 trees (solid destructible), 1 scale |
| `briarwood_reunion` | Top Down 2D | 14×14 | 3 | 3 | Finn, Barnaby (appears via cutscene), bush (rustling animation) |
| `briarwood_path_1` | Top Down 2D | 32×18 | 10 | 7 | Finn, Barnaby (companion), 3 forest slimes, 2 thorn sprites, 1 scale, 1 thorn wall (burnable), 1 log (pushable) |
| `briarwood_path_2` | Top Down 2D | 32×18 | 11 | 7 | Finn, Barnaby, 2 forest slimes, 2 thorn sprites, 2 burnable walls, 1 push log, 1 scale, 1 gem (Heartfire #3) |
| `briarwood_clearing` | Top Down 2D | 20×18 | 5 | 4 | Finn, Barnaby, bridge ruin (decorative), river edge trigger, scale |

### Chapter 4 — Riverbend Village

| Scene Name | Scene Type | Size (tiles) | Total Actors | Max Visible | Notes |
|---|---|---|---|---|---|
| `riverbend_docks` | Top Down 2D | 32×18 | 12 | 8 | Finn, Barnaby, Reedway, 4 NPC villagers, 2 boats (decorative), ferry (solid actor), scale kid NPC, inn door trigger |
| `riverbend_inn` | Top Down 2D | 20×18 | 6 | 5 | Finn, Barnaby, Nessa, notice board (interactive), scale (behind bar), poster (interactive) |
| `riverbend_market` | Top Down 2D | 20×18 | 8 | 6 | Finn, Barnaby, 2 shop stall NPCs, 2 stall item actors, keychain item (Heartfire #4 container), worried parent NPC |
| `riverbend_ferry_dock` | Top Down 2D | 14×14 | 4 | 4 | Finn, Barnaby, Reedway, ferry (trigger) |
| `river_rapids_1` | Platformer | 40×18 | 10 | 7 | Barnaby, 4 river snappers, 2 rock platforms (solid), 1 log platform (moving), 1 scale, 1 checkpoint, 1 current push zone |
| `river_rapids_2` | Platformer | 40×18 | 10 | 7 | Barnaby, 3 river snappers, 2 log platforms (moving), 1 waterfall (hazard), 1 cliff wall (climbable), 1 scale, 1 checkpoint, 1 current zone |
| `river_rapids_3` | Platformer | 32×18 | 7 | 6 | Barnaby, 2 river snappers, 1 mooring post (interactive), 1 scale, 1 checkpoint, 1 current zone |
| `riverbend_ferry_ride` | Top Down 2D | 14×14 | 4 | 4 | Finn, Barnaby, Reedway, lantern (item actor — given to Finn) |

### Chapter 5 — Glimmer Caverns

| Scene Name | Scene Type | Size (tiles) | Total Actors | Max Visible | Notes |
|---|---|---|---|---|---|
| `glimmer_entrance` | Top Down 2D | 14×14 | 3 | 3 | Finn, Barnaby, mine cart (decorative) |
| `glimmer_cavern_1` | Platformer | 40×18 | 12 | 8 | Barnaby (player), Finn (companion), 3 crystal spiders, 2 moving platforms, 2 fire-light triggers, 1 scale, 1 checkpoint, 1 dark zone overlay |
| `glimmer_cavern_2` | Platformer | 40×18 | 14 | 8 | Barnaby, Finn, 3 crystal spiders, 2 cave bats, 3 crystal beam actors, 1 gem (Heartfire #5), 1 scale, 1 checkpoint |
| `glimmer_cavern_3` | Platformer | 32×18 | 10 | 7 | Barnaby, Finn, 3 crystal spiders, 2 cave bats, 1 wall-cling section, 1 scale, 1 checkpoint, 1 pool (item location) |
| `glimmer_holding_chamber` | Top Down 2D | 20×18 | 10 | 8 | Barnaby, Finn, 3 caged dragons (actors in cages), 3 cage doors (interactive), manifest document (interactive), scale |
| `glimmer_golem_arena` | Platformer | 32×24 | 6 | 5 | Barnaby (player), Crystal Golem (boss — multi-tile, counts as 1 actor + 4 joint actors), 1 platform |
| `glimmer_collapse` | Platformer | 14×14 | 4 | 4 | Finn, Barnaby, 2 rockslide actors (animation) |
| `glimmer_escape_1` | Platformer | 40×18 | 10 | 7 | Finn, 4 falling rock hazards, 2 crystal bridge triggers, 1 scale, 1 checkpoint, 1 crumbling platform |
| `glimmer_escape_2` | Platformer | 32×18 | 8 | 6 | Finn, 3 falling debris, 1 vent shaft climbing section, 1 gem (Heartfire #6), 1 checkpoint, 1 exit trigger |

### Chapter 6 — Windhollow Heights

| Scene Name | Scene Type | Size (tiles) | Total Actors | Max Visible | Notes |
|---|---|---|---|---|---|
| `windhollow_arrival` | Top Down 2D | 20×18 | 3 | 3 | Finn, windmill (decorative BG), path trigger |
| `windhollow_sanctuary` | Top Down 2D | 32×32 | 16 | 9 | Finn, Barnaby, Ember, Flint, 3 rescued baby dragons, 4 sanctuary NPCs, gem (Heartfire #7 — from Ember), scale, hawk letter trigger, 2 door triggers |
| `windhollow_overlook` | Top Down 2D | 14×14 | 3 | 3 | Finn, Barnaby, hawk actor (messenger — cutscene) |
| `windmill_gauntlet_1` | Platformer | 40×18 | 12 | 8 | Finn, Barnaby (companion), 3 gale hawks, 2 windmill blade actors, 2 wind gust zones, 1 gear switch, 1 scale, 1 checkpoint |
| `windmill_gauntlet_2` | Platformer | 40×18 | 13 | 8 | Finn, Barnaby, 2 thorn sprites, 2 wind gust zones, 2 rope bridge actors, 2 gear switches, 1 gem (Heartfire #8), 1 scale, 1 checkpoint |
| `windmill_gauntlet_3` | Platformer | 32×18 | 7 | 6 | Finn, Gale Hawk mini-boss, 3 platforms, 2 wind gust zones, scale (no-damage bonus trigger) |
| `windmill_barnaby_glide` | Platformer | 40×18 | 9 | 7 | Barnaby (solo), 3 updraft columns, 2 floating platforms (moving), 1 lever (interactive), 1 scale, 1 debris obstacle |
| `windhollow_exit` | Top Down 2D | 14×14 | 3 | 3 | Finn, Barnaby, transition trigger |

### Chapter 7 — Thornmire Swamp

| Scene Name | Scene Type | Size (tiles) | Total Actors | Max Visible | Notes |
|---|---|---|---|---|---|
| `thornmire_entrance` | Top Down 2D | 20×18 | 8 | 6 | Finn, Barnaby, 3 Gray Wardens (ambush actors), 2 fog overlay actors, 1 cutscene trigger |
| `thornmire_path_1` | Top Down 2D | 32×18 | 11 | 7 | Barnaby (solo), 3 bog frogs, 2 will-o'-wisps, 2 root barriers (burnable), 1 Gray Warden (patrol), 1 scale, 1 checkpoint |
| `thornmire_path_2` | Top Down 2D | 32×18 | 12 | 8 | Barnaby, 3 bog frogs, 2 will-o'-wisps, 2 root barriers, 1 Gray Warden, 1 scale, 1 fog zone, 1 checkpoint |
| `thornmire_sorrel` | Top Down 2D | 20×18 | 5 | 5 | Barnaby, Old Sorrel, toad (on shoulder — part of Sorrel sprite or separate tiny actor), charm (item actor), gem (Heartfire #9) |
| `thornmire_bog` | Platformer | 40×18 | 11 | 7 | Barnaby, 3 bog frogs, 2 sinking platforms, 2 falling branches, 1 gem (Heartfire #10), 1 scale, 1 checkpoint |
| `thornmire_bog_shade_arena` | Platformer | 32×24 | 7 | 6 | Barnaby, Bog Shade (boss — multi-tile, 1 main + 2 tendril actors + 1 crystal core actor), 2 stone platforms |
| `thornmire_exit` | Top Down 2D | 14×14 | 3 | 3 | Barnaby, crate (pushable), scale |
| `vesper_keep_cell` | Top Down 2D | 14×14 | 4 | 4 | Finn, captive dragon (adjacent cell), loose stone (interactive), cell door |

### Chapter 8 — Vesper's Keep

| Scene Name | Scene Type | Size (tiles) | Total Actors | Max Visible | Notes |
|---|---|---|---|---|---|
| `keep_cell_escape` | Top Down 2D | 20×18 | 8 | 6 | Finn, 3 Gray Wardens (patrol), 2 crates (pushable), 1 cell key (item), 1 scale |
| `keep_lower_halls` | Top Down 2D | 32×18 | 12 | 8 | Finn, 4 Gray Wardens, 1 slingshot crate (distraction target), Vesper's study door, locked chest, journal (interactive), scale, gear pickup |
| `keep_rooftop` | Platformer | 40×18 | 11 | 7 | Finn, 3 Heartfire Sentries, 2 wind gust zones, 2 scaffold platforms, 1 scale, 1 checkpoint, 1 wall-jump section |
| `keep_drainage` | Platformer | 40×18 | 10 | 7 | Barnaby (solo), 3 grate barriers (burnable), 2 swim sections, 1 wall-climb section, 1 scale, 1 checkpoint, 1 exit trigger |
| `keep_menagerie` | Top Down 2D | 32×18 | 16 | 9 | Barnaby, Pip, 8 cage actors (interactive — opening animation), 4 baby dragons (freed), 1 scale, 1 cutscene trigger |
| `keep_courtyard` | Top Down 2D | 20×18 | 10 | 7 | Finn, Vex (boss), 3 barrel/crate cover objects, chandelier mechanism, 2 caltrop zones, hedge actor, gate trigger |
| `keep_courtyard_rematch` | Top Down 2D | 20×18 | 10 | 7 | Finn, Grick, Vex, 3 cover objects, 2 trap wire zones, 2 misc obstacles, door trigger |
| `keep_grand_hall` | Top Down 2D | 20×18 | 5 | 5 | Finn, Barnaby, Vesper, Extractor (background, not actor), cutscene trigger |
| `keep_extractor_room` | Platformer | 40×24 | 14 | 9 | Finn/Barnaby (switching), Vesper (boss), 4 conduit actors, Extractor core actor, 4 platforms, 1 gem (Heartfire #12, post-boss), 1 shockwave zone |
| `keep_aftermath` | Top Down 2D | 20×18 | 10 | 8 | Finn, Barnaby, Vesper (defeated), Pip, Ember (arrives), Bramble (arrives), 2 freed dragons, Mrs. Willowby (arrives) |
| `pawsville_ending` | Top Down 2D | 32×32 | 14 | 9 | Finn, Barnaby, Laurel, Mrs. Willowby, Pip, Bramble, Milo, Tommy, Reedway, 3 townsfolk, celebration decorations (BG tiles) |
| `ending_finn_room` | Top Down 2D | 20×18 | 4 | 3 | Finn, Barnaby (sleeping), compass (animated), map (wall decoration) |

---

## Variable Tracking Plan

GB Studio uses global variables (16-bit signed integers) and local variables (per-scene). Key variables for Pawsville:

### Global Variables

| Variable | Type | Range | Purpose |
|----------|------|-------|---------|
| `player_hp` | Integer | 0–6 | Current health (both characters share HP pool) |
| `dragon_scales` | Integer | 0–35 | Dragon Scale count (currency + collectible) |
| `heartfire_gems` | Integer | 0–12 | Heartfire Gem count (true ending tracker) |
| `active_character` | Integer | 0–1 | 0 = Finn, 1 = Barnaby. Determines player sprite and moveset. |
| `story_chapter` | Integer | 1–8 | Current chapter. Controls NPC dialogue variants and world state. |
| `has_slingshot` | Boolean | 0/1 | Finn has slingshot |
| `has_compass` | Boolean | 0/1 | Finn has compass |
| `has_steel_pellets` | Boolean | 0/1 | Slingshot upgraded |
| `has_lantern` | Boolean | 0/1 | Finn has lantern |
| `has_quick_pouch` | Boolean | 0/1 | Fire rate upgrade |
| `has_hardened_scales` | Boolean | 0/1 | Barnaby damage reduction |
| `has_sorrel_charm` | Boolean | 0/1 | Flame Burst unlocked |
| `has_cell_key` | Boolean | 0/1 | Key for Vesper's study chest |
| `health_berries` | Integer | 0–9 | Health Berry count |
| `pep_berries` | Integer | 0–9 | Pep Berry count |
| `grick_defeated` | Boolean | 0/1 | Boss state |
| `golem_defeated` | Boolean | 0/1 | Boss state |
| `bog_shade_defeated` | Boolean | 0/1 | Boss state |
| `vex_defeated` | Boolean | 0/1 | Boss state |
| `duo_defeated` | Boolean | 0/1 | Boss state |
| `vesper_defeated` | Boolean | 0/1 | Boss state / ending trigger |
| `game_complete` | Boolean | 0/1 | Normal ending seen — unlocks Free Roam |
| `true_ending_seen` | Boolean | 0/1 | True ending seen |
| `scale_flags_1` | Bitfield | 16-bit | Tracks Dragon Scales 1–16 (each bit = one scale collected) |
| `scale_flags_2` | Bitfield | 16-bit | Tracks Dragon Scales 17–32 |
| `scale_flags_3` | Bitfield | 16-bit | Tracks Dragon Scales 33–35 (bits 0–2 used) |
| `gem_flags` | Bitfield | 16-bit | Tracks Heartfire Gems 1–12 (bits 0–11) |

**Total global variables:** ~30. GB Studio 4.x supports up to 512 global variables — well within budget.

### Local Variables (Per-Scene, Examples)

| Scene | Variable | Purpose |
|-------|----------|---------|
| `briarwood_campsite_arena` | `grick_hp` | Boss HP tracking (local to boss scene) |
| `glimmer_golem_arena` | `golem_phase`, `joints_cracked` | Boss phase and joint state |
| `keep_extractor_room` | `vesper_phase`, `conduits_destroyed` | Final boss phase tracking |
| Any platformer | `checkpoint_x`, `checkpoint_y` | Last checkpoint position for respawn |

---

## Plugin List and Purposes

| Plugin | Purpose | Notes |
|--------|---------|-------|
| **Companion Follow** | Inactive character follows active character | Standard companion plugin for GB Studio 4.x. Companion follows at 2-tile distance, matches player facing. Non-collidable. |
| **Camera Lock (Platformer)** | Smooth camera follow with deadzone | Prevents jittery camera in platformer scenes. Deadzone: 32×32 px centered. Camera only moves when player exits the deadzone. |
| **Save System** | Persistent save to SRAM | Single save slot. Auto-saves at scene transitions. Manual save available from pause menu. Saves all global variables. |
| **Timer / Delay** | Timed events (boss patterns, platform movement) | Used for consistent timing on boss attack patterns, moving platforms, and environmental hazards. |
| **Screen Shake** | Rumble effect on impacts | Triggered on boss attacks (Ground Slam, Shockwave), damage taken, and environmental events (cave-in, explosions). Intensity: 2px displacement, 4–8 frames duration. |
| **Variable-Width Font** | Custom text rendering | Enables proportional-width font in dialogue boxes for cleaner text appearance. |

---

## Asset Folder Naming Conventions

```
project/
├── assets/
│   ├── backgrounds/
│   │   ├── pawsville/
│   │   │   ├── pawsville_home.png
│   │   │   ├── pawsville_town_square.png
│   │   │   └── ...
│   │   ├── mosshide/
│   │   ├── briarwood/
│   │   ├── riverbend/
│   │   ├── glimmer/
│   │   ├── windhollow/
│   │   ├── thornmire/
│   │   ├── keep/
│   │   └── ui/
│   │       ├── title_screen.png
│   │       └── credits_bg.png
│   ├── sprites/
│   │   ├── player/
│   │   │   ├── finn_topdown.png
│   │   │   ├── finn_platformer.png
│   │   │   ├── barnaby_topdown.png
│   │   │   └── barnaby_platformer.png
│   │   ├── npcs/
│   │   │   ├── laurel.png
│   │   │   ├── willowby.png
│   │   │   ├── pip.png
│   │   │   ├── milo.png
│   │   │   ├── bramble.png
│   │   │   ├── reedway.png
│   │   │   ├── ember.png
│   │   │   ├── sorrel.png
│   │   │   ├── tommy.png
│   │   │   ├── nessa.png
│   │   │   ├── flint.png
│   │   │   └── generic_villager_[1-4].png
│   │   ├── enemies/
│   │   │   ├── cave_beetle.png
│   │   │   ├── cave_bat.png
│   │   │   ├── forest_slime.png
│   │   │   ├── thorn_sprite.png
│   │   │   ├── river_snapper.png
│   │   │   ├── crystal_spider.png
│   │   │   ├── gale_hawk.png
│   │   │   ├── bog_frog.png
│   │   │   ├── will_o_wisp.png
│   │   │   ├── gray_warden.png
│   │   │   └── heartfire_sentry.png
│   │   ├── bosses/
│   │   │   ├── grick.png
│   │   │   ├── vex.png
│   │   │   ├── crystal_golem.png
│   │   │   ├── bog_shade.png
│   │   │   ├── vesper.png
│   │   │   ├── crystal_vesper.png
│   │   │   └── gale_hawk_boss.png
│   │   ├── items/
│   │   │   ├── dragon_scale.png
│   │   │   ├── heartfire_gem.png
│   │   │   ├── health_berry.png
│   │   │   ├── pep_berry.png
│   │   │   ├── slingshot_pellet.png
│   │   │   └── chest.png
│   │   └── effects/
│   │       ├── fire_puff.png
│   │       ├── slingshot_pellet_fx.png
│   │       ├── smoke_bomb.png
│   │       ├── crystal_shard.png
│   │       ├── heartfire_beam.png
│   │       └── splash.png
│   ├── tilesets/
│   │   ├── pawsville_exterior.png
│   │   ├── pawsville_interior.png
│   │   ├── mosshide_cave.png
│   │   ├── briarwood_forest.png
│   │   ├── riverbend_village.png
│   │   ├── river_rapids.png
│   │   ├── glimmer_caverns.png
│   │   ├── windhollow_exterior.png
│   │   ├── windhollow_interior.png
│   │   ├── thornmire_swamp.png
│   │   ├── keep_interior.png
│   │   ├── keep_exterior.png
│   │   └── ui_tiles.png
│   ├── music/
│   │   ├── mus_pawsville_morning.uge
│   │   ├── mus_pawsville_worried.uge
│   │   ├── mus_investigation.uge
│   │   ├── ... (one .uge file per track)
│   │   └── mus_credits.uge
│   ├── sounds/
│   │   ├── sfx_slingshot_fire.vgm
│   │   ├── sfx_fire_breath.vgm
│   │   ├── ... (one file per SFX)
│   │   └── sfx_heartfire_pulse.vgm
│   └── fonts/
│       └── pawsville_font.png
```

**Naming rules:**
- All lowercase, underscores for spaces.
- Prefixes: `mus_` for music, `sfx_` for sound effects.
- Sprites named by character or entity, not by animation state (states are defined within the sprite sheet).
- Backgrounds named by scene name, matching the scene list.
- Tilesets named by area.

---

## Build and Export Recommendations

### ROM Size

GBC cartridge ROMs range from 32 KB to 8 MB. Pawsville should target a **2 MB ROM** (the most common GBC cartridge size for mid-sized games). GB Studio 4.x handles ROM banking automatically.

### Save Data

SRAM (battery-backed save RAM) for persistent save. One save slot. 8 KB SRAM is sufficient.

### Testing

- Test on **BGB** (accurate GBC emulator) for development.
- Test on **actual GBC hardware** via flash cart before finalizing.
- Verify actor counts per scene: if any scene shows sprite flickering, reduce visible actors.
- Verify all scene transitions load cleanly (no garbage tiles during fade).
- Verify save/load round-trips all global variables correctly.

### Color Mode

- Project set to **GBC Color Only** — will not run on original DMG Game Boy.
- All background palettes and sprite palettes assume GBC hardware.

### Performance Notes

- Scenes with 32×32 tile maps and 12+ actors may experience minor slowdown on hardware. If so, reduce ambient/decorative actors first (butterflies, decorative objects).
- Moving platform actors in platformer scenes should use fixed paths (not calculated) to minimize CPU cost.
- Boss multi-tile sprites (Crystal Golem, Bog Shade, Crystal Vesper) should use the GB Studio metasprite system, not multiple independent actors, to reduce actor count overhead.
