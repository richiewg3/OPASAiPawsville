# 12 — Pixel Art Asset List

Every visual asset needed to ship Pawsville, organized by category. All assets use the GBC's 4-color-per-palette constraint. Sprite palette slot 0 is always transparent.

---

## PLAYER CHARACTER SPRITES

### Finn

| Asset | Filename | Size | Frames | Palette Slot | Description |
|-------|----------|------|--------|-------------|-------------|
| Finn Top-Down | `finn_topdown.png` | 16×16 per frame | 44 frames total | Sprite Palette 1 | Idle (4 dirs × 1 frame), Walk (4 dirs × 4 frames), Slingshot aim (4 dirs × 1 frame), Slingshot fire (4 dirs × 1 frame), Throw (4 dirs × 1 frame), Hurt (1 frame), Push (4 dirs × 1 frame), Interact (1 frame), Sleep (1 frame), Celebrate (2 frames) |
| Finn Platformer | `finn_platformer.png` | 16×16 per frame | 22 frames total | Sprite Palette 1 | Idle (1), Run (4), Jump (1), Fall (1), Land (1), Wall Slide (1), Wall Jump (1), Climb Ladder (2), Dash (2), Slingshot Aim (1), Slingshot Fire (1), Hurt (1), Charged (1 — glowing variant), Slingshot Up-Aim (1), Slingshot Down-Aim (1), Crouch (1), Death (1) |

**Finn Palette (Sprite Palette 1):**
`Transparent | #F8D8A8 (peach) | #F8C838 (gold-yellow) | #583820 (dark brown)`

### Barnaby

| Asset | Filename | Size | Frames | Palette Slot | Description |
|-------|----------|------|--------|-------------|-------------|
| Barnaby Top-Down | `barnaby_topdown.png` | 16×16 per frame | 42 frames total | Sprite Palette 2 | Idle (4 dirs × 1 frame), Walk (4 dirs × 4 frames), Fire Breath (4 dirs × 1 frame), Tail Whip (4 dirs × 1 frame), Hurt (1), Sleep (1), Happy (2), Scared (1), Heartfire Glow (1 — cutscene) |
| Barnaby Platformer | `barnaby_platformer.png` | 16×16 per frame | 24 frames total | Sprite Palette 2 | Idle (1), Run (4), Jump (1), Glide (2), Fall (1), Land (1), Wall Cling (1), Wall Climb (2), Swim (2), Fire Breath (1), Charge Dash (2), Hurt (1), Climb Ladder (2), Flame Burst (2), Death (1) |

**Barnaby Palette (Sprite Palette 2):**
`Transparent | #D0E868 (pale yellow-green) | #40A828 (bright green) | #183810 (dark forest green)`

---

## NPC SPRITES

All NPC sprites are 16×16 unless otherwise noted. NPCs share palette slots where possible to conserve the 8 sprite palette limit per scene.

| Asset | Filename | Size | Frames | Palette Slot | Notes |
|-------|----------|------|--------|-------------|-------|
| Laurel | `laurel.png` | 16×16 | 10 | Sprite Palette 3 | Idle (4 dirs), Walk (4 dirs × 1 frame), Worried (1), Hug (1) |
| Mrs. Willowby | `willowby.png` | 16×16 | 8 | Sprite Palette 4 | Idle (4 dirs × 1 frame), Walk (2 dirs × 1 frame), Crying (1), Hug Pip (1) |
| Pip | `pip.png` | 8×8 | 7 | Sprite Palette 5 | Idle (1), Walk (2), Scared (1), Nuzzle (1), Chirp (1), In-cage (1) |
| Milo | `milo.png` | 16×16 | 8 | Sprite Palette 3 | Idle (4 dirs), Walk (2 dirs), Excited (1), Reading (1). Shares Laurel's palette (recolored in-sheet). |
| Chief Bramble | `bramble.png` | 16×16 | 6 | Sprite Palette 6 | Idle (4 dirs), Walk (1 dir), Worried (1) |
| Tommy | `tommy.png` | 16×16 | 4 | Sprite Palette 1 | Idle (2 dirs), Walk (1 dir), Pointing (1). Reuses Finn's palette. |
| Captain Reedway | `reedway.png` | 16×16 | 7 | Sprite Palette 6 | Idle (4 dirs), Walk (1 dir), Give Item (1), Steering (1). Shares Bramble's palette. |
| Ember | `ember.png` | 16×16 | 7 | Sprite Palette 7 | Idle (4 dirs), Walk (1 dir), Pointing (1), Angry (1) |
| Old Sorrel | `sorrel.png` | 16×16 | 6 | Sprite Palette 4 | Idle (2 dirs), Walk (1 dir), Pointing Stick (1), Recognizing (1), Toad on shoulder included. Shares Willowby's palette. |
| Flint | `flint.png` | 16×16 | 4 | Sprite Palette 3 | Idle (2 dirs), Walk (1 dir), Excited (1). Shares Milo's palette. |
| Nessa | `nessa.png` | 16×16 | 4 | Sprite Palette 3 | Idle (2 dirs), Walk (1 dir), Talking (1). Shares palette. |
| Generic Villager A | `villager_a.png` | 16×16 | 4 | Sprite Palette 3 | Male, brown hair. Idle (2 dirs), Walk (2 dirs). |
| Generic Villager B | `villager_b.png` | 16×16 | 4 | Sprite Palette 3 | Female, red hair. Idle (2 dirs), Walk (2 dirs). |
| Generic Villager C | `villager_c.png` | 16×16 | 4 | Sprite Palette 6 | Male, cap. Idle (2 dirs), Walk (2 dirs). |
| Generic Villager D | `villager_d.png` | 16×16 | 4 | Sprite Palette 4 | Female, elderly. Idle (2 dirs), Walk (2 dirs). |
| Captured Dragon (Blue) | `dragon_blue.png` | 8×8 | 3 | Sprite Palette 8 | Idle (1), In-cage (1), Freed (1) |
| Captured Dragon (Orange) | `dragon_orange.png` | 8×8 | 3 | Sprite Palette 8 | Same states. Palette swap within sheet. |
| Captured Dragon (White) | `dragon_white.png` | 8×8 | 3 | Sprite Palette 8 | Same states. Palette swap within sheet. |

**NPC Palette Assignments:**

| Palette Slot | Hex Values | Used By |
|-------------|-----------|---------|
| Sprite Palette 3 | `Trans | #F8D8B0 | #38A850 | #A03010` | Laurel, Milo, Flint, Nessa, Villager A, Villager B |
| Sprite Palette 4 | `Trans | #F8E8D0 | #B898D8 | #585868` | Mrs. Willowby, Old Sorrel, Villager D |
| Sprite Palette 5 | `Trans | #F8E8F0 | #F080A0 | #802848` | Pip |
| Sprite Palette 6 | `Trans | #D8B888 | #3858A8 | #282838` | Bramble, Reedway, Villager C |
| Sprite Palette 7 | `Trans | #F8C0A0 | #A04030 | #181828` | Ember |
| Sprite Palette 8 | `Trans | varies | varies | varies` | Baby dragons (palette swapped per scene) |

---

## ENEMY SPRITES

| Asset | Filename | Size | Frames | Palette Slot | Notes |
|-------|----------|------|--------|-------------|-------|
| Cave Beetle | `cave_beetle.png` | 16×8 | 5 | Sprite Palette 3 (scene-dependent swap) | Idle (1), Walk (2), Charge (1), Flipped (1) |
| Cave Bat | `cave_bat.png` | 16×8 | 4 | Sprite Palette 4 (swap) | Hanging (1), Swoop (1), Fly (2) |
| Forest Slime | `forest_slime.png` | 16×16 | 5 | Sprite Palette 3 (swap) | Idle (1), Hop (2), Split (1), Defeated (1) |
| Forest Slime Small | `forest_slime_small.png` | 8×8 | 3 | Sprite Palette 3 (swap) | Idle (1), Hop (2) — spawned from large slime split |
| Thorn Sprite | `thorn_sprite.png` | 16×16 | 3 | Sprite Palette 4 (swap) | Idle (1), Fire (1), Wither (1) |
| Thorn Projectile | `thorn_projectile.png` | 8×8 | 2 | Sprite Palette 4 (swap) | Spinning thorn (2-frame loop) |
| River Snapper | `river_snapper.png` | 16×8 | 2 | Sprite Palette 5 (swap) | Leap (1), Splash (1) |
| Crystal Spider | `crystal_spider.png` | 16×16 | 5 | Sprite Palette 5 (swap) | Cling (1), Drop (1), Skitter (2), Shatter (1) |
| Gale Hawk | `gale_hawk.png` | 16×16 | 4 | Sprite Palette 6 (swap) | Glide (1), Swoop (1), Flap Gust (1), Defeated (1) |
| Gale Hawk Boss | `gale_hawk_boss.png` | 16×24 | 5 | Sprite Palette 6 (swap) | Same states as standard + Talon Rake (1). Larger sprite. |
| Bog Frog | `bog_frog.png` | 16×16 | 4 | Sprite Palette 4 (swap) | Idle (1), Tongue Attack (1), Hop (1), Splash (1) |
| Will-o'-Wisp | `will_o_wisp.png` | 8×8 | 2 | Sprite Palette 8 (swap) | Float (1), Flare (1) |
| Gray Warden | `gray_warden.png` | 16×16 | 6 | Sprite Palette 6 (swap) | Idle (1), Walk (2), Attack (1), Alert (1), Defeated (1) |
| Heartfire Sentry | `heartfire_sentry.png` | 16×16 | 5 | Sprite Palette 7 (swap) | Walk (2), Fire (1), Alert (1), Destroyed (1) |

**Enemy Palette Notes:** Enemies reuse NPC palette slots via per-scene palette swapping. In any given scene, only the enemies and NPCs present in that scene need palettes. Since enemies and NPCs rarely share scenes (NPCs in towns, enemies in combat levels), the same palette slots are repurposed. Each enemy's colors are defined in 03_characters.md and loaded into the appropriate slot for scenes where that enemy appears.

---

## BOSS SPRITES

| Asset | Filename | Size | Frames | Palette Slot | Notes |
|-------|----------|------|--------|-------------|-------|
| Grick | `grick.png` | 16×24 | 8 | Sprite Palette 6 | Idle (1), Walk (2), Charge (1), Punch (1), Stunned (1), Defeated (1), Argue (1) |
| Vex | `vex.png` | 16×16 | 8 | Sprite Palette 7 | Idle (1), Walk (2), Throw Smokebomb (1), Set Trap (1), Dodge (1), Defeated (1), Flee (1) |
| Crystal Golem | `crystal_golem.png` | 32×32 | 7 | Sprite Palette 5 | Idle (1), Walk (1), Slam (1), Sweep (1), Overheat (1), Beam (1), Crumble (1). Composed of 4 metasprite quadrants. |
| Crystal Golem Joints | `crystal_golem_joints.png` | 8×8 | 3 | Sprite Palette 5 | Normal (1), Heated (1), Cracked (1). Overlaid on golem body at joint positions. |
| Bog Shade | `bog_shade.png` | 32×32 | 8 | Sprite Palette 4 | Rise (1), Idle (1), Slam (1), Wave (1), Reform (1), Core Exposed (1), Destroyed (1), Tendril Attack (1). Composed of 4 metasprite quadrants. |
| Bog Shade Tendrils | `bog_shade_tendrils.png` | 16×16 | 3 | Sprite Palette 4 | Extended (1), Severed (1), Reforming (1). Two tendrils, separate actors. |
| Bog Shade Core | `bog_shade_core.png` | 8×8 | 2 | Sprite Palette 8 | Hidden (1), Exposed (1). Red crystal. |
| Vesper (Normal) | `vesper.png` | 16×24 | 10 | Sprite Palette 7 | Idle (1), Walk (2), Gesture (1), Command (1), Attack Beam (1), Shield (1), Teleport Out (1), Teleport In (1), Defeated (1) |
| Crystal Vesper | `crystal_vesper.png` | 32×32 | 8 | Sprite Palette 8 | Float (1), Energy Arc (1), Crystal Rain (1), Shatter Armor (1), Stagger (1), Shockwave Slam (1), Desperate Plea (1), Final Collapse (1). Composed of 4 metasprite quadrants. |
| Vesper (Defeated/Aged) | `vesper_defeated.png` | 16×16 | 2 | Sprite Palette 4 | Kneeling (1), Eyes closed (1). Smaller sprite — she has shrunk. |

---

## ITEM AND COLLECTIBLE SPRITES

| Asset | Filename | Size | Frames | Palette Slot | Notes |
|-------|----------|------|--------|-------------|-------|
| Dragon Scale | `dragon_scale.png` | 8×8 | 2 | Sprite Palette 2 | Idle shimmer (2-frame loop). Green, translucent. |
| Heartfire Gem | `heartfire_gem.png` | 8×8 | 4 | Sprite Palette 2 | Pulsing glow (4-frame loop). Bright green, radiant. |
| Health Berry | `health_berry.png` | 8×8 | 1 | Sprite Palette 5 | Static. Red berry cluster. |
| Pep Berry | `pep_berry.png` | 8×8 | 2 | Sprite Palette 5 | Sparkling (2-frame loop). Golden berry, rare. |
| Chest (Closed) | `chest_closed.png` | 16×8 | 1 | Sprite Palette 3 | Brown wooden chest. |
| Chest (Open) | `chest_open.png` | 16×8 | 1 | Sprite Palette 3 | Same chest, lid open. |
| Slingshot Pellet | `slingshot_pellet.png` | 8×8 | 1 | Sprite Palette 1 | Small round projectile. |
| Slingshot Pellet (Charged) | `slingshot_pellet_charged.png` | 8×8 | 2 | Sprite Palette 1 | Glowing projectile (2-frame pulse). |
| Checkpoint Lantern | `checkpoint_lantern.png` | 8×16 | 2 | Sprite Palette 3 | Unlit (1), Lit (1 — flickering via palette animation). |
| Key Item Icons (Inventory) | `key_item_icons.png` | 8×8 × 9 icons | 1 each | UI Palette (BG Palette 8) | Slingshot, Compass, Clipping, Steel Pellets, Lantern, Quick Pouch, Hardened Scales, Charm, Cell Key. Displayed in inventory screen. |
| Smoke Bomb Cloud | `smoke_bomb.png` | 16×16 | 3 | Sprite Palette 7 | Expanding cloud (3-frame animation). Vex's attack. |
| Caltrop | `caltrop.png` | 8×8 | 1 | Sprite Palette 7 | Static. Small spiky hazard. |
| Dagger (Projectile) | `dagger.png` | 8×8 | 2 | Sprite Palette 7 | Spinning (2-frame loop). Vex's ranged attack. |

---

## EFFECT SPRITES

| Asset | Filename | Size | Frames | Palette Slot | Notes |
|-------|----------|------|--------|-------------|-------|
| Fire Puff | `fire_puff.png` | 16×16 | 3 | Sprite Palette 2 | Barnaby's fire breath — expanding puff (3 frames). |
| Flame Burst | `flame_burst.png` | 16×16 | 4 | Sprite Palette 2 | Larger fire blast — expanding ring (4 frames). |
| Explosion (Small) | `explosion_small.png` | 16×16 | 4 | Sprite Palette 8 | Enemy defeat poof (4 frames). |
| Crystal Shard | `crystal_shard.png` | 8×8 | 2 | Sprite Palette 5 | Falling shard — spinning (2 frames). Crystal Golem and Crystal Vesper attacks. |
| Heartfire Beam | `heartfire_beam.png` | 8×8 (tileable) | 2 | Sprite Palette 8 | Beam segment — animated pulse (2 frames). Extractor and Vesper attacks. |
| Water Splash | `splash.png` | 16×8 | 3 | Sprite Palette 5 | Splash on water impact (3 frames). |
| Wind Lines | `wind_lines.png` | 8×8 (tileable) | 2 | Sprite Palette 8 | Horizontal streaks for wind gust effect (2-frame scroll). |
| Heartfire Glow | `heartfire_glow.png` | 16×16 | 4 | Sprite Palette 2 | Green glow around Barnaby during heartfire moments (4-frame pulse). Cutscene only. |
| Damage Flash Overlay | — | Full screen | 1 | Palette swap | Not a sprite — implemented via 2-frame palette swap to white. |
| Star Stun | `star_stun.png` | 8×8 | 2 | Sprite Palette 1 | Circling stars above stunned enemy (2-frame rotation). |

---

## TILESETS

Each tileset is a single PNG containing all tiles needed for scenes in that area. GBC allows 256 background tiles per scene (16×16 tile sheet). Tilesets must be designed to maximize reuse — repeating patterns for floors, walls, and decorative edges.

| Asset | Filename | Tile Count (est.) | Palette Slots Used | Description |
|-------|----------|-------------------|-------------------|-------------|
| Pawsville Exterior | `pawsville_exterior.png` | ~180 | BG 1–4 | Grass, paths, cottage walls, roofs, fences, flowers, trees, fountain, signs. Warm greens and browns. |
| Pawsville Interior | `pawsville_interior.png` | ~150 | BG 1–4 | Wood floors, walls, furniture, shelves, windows, doors, rugs, fireplace. Shared across Finn's house, store, Willowby's, museum. |
| Mosshide Cave | `mosshide_cave.png` | ~160 | BG 1–4 | Stone walls, glowing moss, stalactites, stalagmites, underground pools, moss platforms, mine cart tracks, crystal switches. |
| Briarwood Forest | `briarwood_forest.png` | ~180 | BG 1–4 | Tree trunks, canopy, ferns, fallen leaves, dirt paths, thorn walls, logs, campfire, mud patches, river edge. |
| Riverbend Village | `riverbend_village.png` | ~180 | BG 1–5 | Wooden docks, boats, water, building facades, market stalls, inn interior, lanterns, barrels, fish crates. |
| River Rapids | `river_rapids.png` | ~120 | BG 1–3 | Fast water (animated), rocks, cliff faces, logs, waterfall, foam, mooring posts. Platformer tileset. |
| Glimmer Caverns | `glimmer_caverns.png` | ~200 | BG 1–5 | Crystal formations (multiple colors), dark stone, crystal bridges, beam tracks, cage bars, industrial elements for holding chamber. Most colorful tileset. |
| Windhollow Exterior | `windhollow_exterior.png` | ~180 | BG 1–4 | Grass (wind-blown), stone paths, windmill structures, rope bridges, cliff edges, sky, clouds, sanctuary buildings. |
| Windhollow Interior | `windhollow_interior.png` | ~120 | BG 1–3 | Stone walls, hay bales, dragon perches, wooden beams, cork board, bookshelves. Sanctuary interiors. |
| Thornmire Swamp | `thornmire_swamp.png` | ~180 | BG 1–4 | Murky water, gnarled trees, roots, fog overlay tiles, houseboat planks, mud, reeds, lantern light. Darkest tileset. |
| Keep Interior | `keep_interior.png` | ~200 | BG 1–5 | Stone walls, iron bars, gilded decorations, birdcage motifs, chandeliers, crates, cell bars, Extractor machinery. |
| Keep Exterior | `keep_exterior.png` | ~140 | BG 1–4 | Stone fortress walls, parapets, scaffolding, courtyard tiles, hedges, archway, menagerie tent canvas. |
| UI Tiles | `ui_tiles.png` | ~80 | BG 8 | Dialogue box border, dialogue box fill, heart icons (full/half/empty), boss HP bar, menu borders, inventory grid, cursor, arrow indicators, character portraits (Finn 16×16, Barnaby 16×16). |

---

## BACKGROUND IMAGES

Full-screen or large background images used for specific scenes.

| Asset | Filename | Size | Palette Slots | Description |
|-------|----------|------|--------------|-------------|
| Title Screen | `title_screen.png` | 160×144 | BG 1–7 | Game logo "PAWSVILLE" with Finn and Barnaby silhouetted against a sunrise over rolling hills. "Press Start" prompt at bottom. |
| Credits Background | `credits_bg.png` | 160×144 | BG 1–4 | Simple warm-toned background (sunset sky gradient using dithering) for credits text overlay. |
| Game Over Screen | `game_over.png` | 160×144 | BG 1–2 | Minimal: "Try Again?" text on dark background with small knocked-out character sprite. |
| Ending Illustration 1 | `ending_1.png` | 160×144 | BG 1–6 | Normal ending: Finn and Barnaby on their porch, watching the sunset. |
| Ending Illustration 2 | `ending_2.png` | 160×144 | BG 1–7 | True ending: Barnaby glowing with Guardian heartfire, Finn beside him, Heartfire Gems orbiting. |
| Credits Vignettes (×6) | `credits_vignette_[1-6].png` | 160×80 (half-screen) | BG 1–4 | Six small illustrated scenes showing future adventures (true ending credits). Half-screen to allow credits text on the other half. |

---

## FONT

| Asset | Filename | Size | Notes |
|-------|----------|------|-------|
| Custom Font | `pawsville_font.png` | 8×8 per character, ~96 characters | Variable-width font sheet. A–Z, a–z, 0–9, punctuation, special symbols (♥, ►, ▼, ★). Rounded, friendly sans-serif. White on transparent. |

---

## ASSET COUNT SUMMARY

| Category | Count |
|----------|-------|
| Player sprite sheets | 4 (Finn TD, Finn PF, Barnaby TD, Barnaby PF) |
| NPC sprite sheets | 18 (named NPCs + 4 generic villagers + 3 baby dragons) |
| Enemy sprite sheets | 13 (11 standard + 2 variants) |
| Boss sprite sheets | 12 (6 bosses with sub-components) |
| Item/collectible sprites | 14 |
| Effect sprites | 10 |
| Tilesets | 13 |
| Background images | 10 (title, credits, endings, vignettes) |
| Font | 1 |
| UI tile sheet | 1 |
| **Total unique art assets** | **~96** |

---

## PALETTE SLOT ALLOCATION (Per-Scene Planning)

Since each scene can only use 8 sprite palettes, allocations must be planned per scene. Here is the general allocation strategy:

**Standard Town Scene (e.g., Pawsville Town Square):**

| Slot | Assignment |
|------|-----------|
| Sprite Palette 1 | Finn |
| Sprite Palette 2 | Barnaby (companion) |
| Sprite Palette 3 | Laurel / Milo / generic NPCs |
| Sprite Palette 4 | Mrs. Willowby / elderly NPCs |
| Sprite Palette 5 | Pip / items |
| Sprite Palette 6 | Bramble / Reedway |
| Sprite Palette 7 | (unused or effects) |
| Sprite Palette 8 | Collectibles / effects |

**Standard Combat Scene (e.g., Briarwood Path):**

| Slot | Assignment |
|------|-----------|
| Sprite Palette 1 | Finn |
| Sprite Palette 2 | Barnaby / Dragon Scales / Heartfire Gems |
| Sprite Palette 3 | Forest Slimes / Chests |
| Sprite Palette 4 | Thorn Sprites / Bats |
| Sprite Palette 5 | Items (berries) |
| Sprite Palette 6 | (unused) |
| Sprite Palette 7 | (unused) |
| Sprite Palette 8 | Effects (explosions, fire) |

**Boss Scene (e.g., Crystal Golem Arena):**

| Slot | Assignment |
|------|-----------|
| Sprite Palette 1 | (unused — Finn is companion, non-sprite) |
| Sprite Palette 2 | Barnaby (player) |
| Sprite Palette 3 | (unused) |
| Sprite Palette 4 | (unused) |
| Sprite Palette 5 | Crystal Golem body + joints |
| Sprite Palette 6 | (unused) |
| Sprite Palette 7 | (unused) |
| Sprite Palette 8 | Effects (crystal shards, fire, explosions) |

Boss scenes have ample palette headroom because only the player and boss need sprite palettes. This allows bosses to use richer, more detailed palettes.
