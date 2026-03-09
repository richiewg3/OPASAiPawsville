# 05 — Gameplay Systems

---

## Health System

Both characters share the same health framework but with distinct visual theming.

**Health Points:** 6 HP maximum (displayed as 3 hearts, each heart has two halves).

**Damage:** Most enemies deal 1 HP (half a heart). Bosses deal 2 HP (one full heart). Environmental hazards (spikes, falling) deal 1 HP.

**Recovery:** Health berries restore 2 HP (one heart). Health can be found in breakable objects (crates, pots, crystal clusters) during levels. Entering a new chapter restores full health. No persistent healing items between scenes — this prevents hoarding and keeps moment-to-moment tension high.

**Death/Respawn:** If a character's HP reaches 0, they are knocked out. The screen flashes, the character falls, and the player restarts from the most recent checkpoint. In top-down scenes, checkpoints are scene entry points. In platformer scenes, checkpoints are placed every 1–2 screens of content (marked by a small glowing lantern on the ground).

**Lives:** Infinite lives. This is a kid-friendly game. The only penalty for death is repeating the current section from the last checkpoint. No game-over screen.

---

## Finn — Full Moveset and Combat System

### Top-Down Mode

| Input | Action | Description |
|-------|--------|-------------|
| D-pad | Move | 8-directional movement. Normal walk speed. |
| A button | Interact / Confirm | Talk to NPCs, read signs, open chests, pick up items. |
| B button | Slingshot | Fire a pellet in the direction Finn is facing. Pellet travels in a straight line, hits first solid object or enemy. Moderate range (~6 tiles). |
| B button (hold + release) | Charged Shot | Hold B for 1 second to charge. Releases a glowing pellet that travels further (~10 tiles) and deals double damage. Visual tell: Finn glows faintly while charging. |
| A button (near object) | Pick Up / Throw | Finn can pick up small objects (rocks, pots, crates) and throw them. Thrown objects deal damage to enemies and can trigger switches. Throw direction matches facing direction. |
| Select | Inventory | Open item menu (see 09_ui_ux.md). |
| Start | Pause / Map | Pause menu with area map. |

### Platformer Mode

| Input | Action | Description |
|-------|--------|-------------|
| D-pad left/right | Move | Horizontal movement. |
| A button | Jump | Standard jump. Variable height based on button hold duration. |
| A button (in air) | Double Jump | Second jump while airborne. Smaller height than first jump. |
| A button (near wall) | Wall Jump | Kick off a wall surface. Requires pressing away from the wall + A. |
| D-pad down (in air near wall) | Wall Slide | Slide slowly down a wall surface. Reduces fall speed. |
| B button | Slingshot | Fire horizontally in facing direction. Can be aimed slightly up or down by holding D-pad during fire. |
| B button (hold) | Charged Shot | Same as top-down. Finn cannot move while charging but can jump-cancel. |
| D-pad up (on ladder) | Climb | Climb ladders. D-pad down to descend. |
| A button (at ledge) | Coyote Jump | 6-frame coyote time window after walking off a ledge — allows jump input after leaving the platform. |
| D-pad + D-pad (quick tap) | Dash | Quick horizontal burst. Short distance (~3 tiles). 0.5 second cooldown. Brief invincibility frames during dash. |

### Finn's Combat Identity

Finn is a **ranged/tactical fighter**. His slingshot keeps him at a safe distance. His thrown objects interact with the environment. His charged shot rewards patient play. In boss fights, Finn's challenge is positioning and timing — staying out of range while landing shots on weak points.

**Upgrades (acquired through story progression):**

| Upgrade | When Acquired | Effect |
|---------|--------------|--------|
| Slingshot (base) | Start of game | Standard pellet, 1 damage |
| Steel Pellets | Riverbend market (Chapter 4) | Pellets break cracked walls and stun enemies briefly |
| Lantern | Reedway gift (Chapter 4) | Illuminates dark areas in top-down mode (passive) |
| Charged Shot | Learned in Mosshide Cave (Chapter 2) | Hold B to charge, double damage and range |
| Quick Pouch | Windhollow Sanctuary (Chapter 6) | Slingshot fire rate slightly increased |

---

## Barnaby — Full Moveset, Combat, and Dragon Abilities

### Top-Down Mode

| Input | Action | Description |
|-------|--------|-------------|
| D-pad | Move | 8-directional movement. Slightly faster than Finn. |
| A button | Interact / Confirm | Talk, read, open. Same as Finn. |
| B button | Fire Breath | Short-range fire puff in facing direction (~3 tiles). Hits all enemies in a small cone. Burns thorn walls, lights torches, melts ice. |
| B button (hold + release) | Flame Burst | Hold B for 1.5 seconds. Releases a larger fire blast (~5 tiles) that ignites the ground briefly, dealing area damage. Costs time to charge — leaves Barnaby vulnerable. |
| A button (near object) | Tail Whip | Barnaby swings his tail in an arc. Short range, hits a 90-degree arc in front of him. Knocks enemies back. Can deflect certain projectiles. |
| Select | Inventory | Barnaby can view items but cannot use Finn's tool items (slingshot pellets, lantern). He can use health berries. |
| Start | Pause / Map | Same as Finn. |

### Platformer Mode

| Input | Action | Description |
|-------|--------|-------------|
| D-pad left/right | Move | Horizontal movement. Slightly faster than Finn. |
| A button | Jump | Standard jump. Slightly lower than Finn's — Barnaby is heavier. |
| A button (hold in air) | Glide | Wings spread, horizontal drift. Barnaby descends slowly while moving forward. Can cover wide horizontal gaps that Finn cannot. Glide lasts ~2 seconds before wings tire. |
| B button | Fire Breath | Horizontal fire puff. Same range and behavior as top-down. |
| D-pad toward wall | Wall Cling | Barnaby grabs the wall with his claws and holds position. No time limit. |
| D-pad up/down (on wall) | Wall Climb | Barnaby climbs vertically on any wall surface. Finn cannot do this. Moderate speed. |
| A button (on wall) | Wall Jump | Kick off wall, same as Finn. |
| D-pad + D-pad (quick tap) | Charge Dash | Head-down lunge forward (~4 tiles). Deals damage to enemies on contact. Brief invincibility. Slightly longer range than Finn's dash but longer recovery. |
| D-pad up (on ladder) | Climb | Same as Finn. |
| A button (over water) | Swim | Barnaby can swim through water sections. D-pad to move, A to dive briefly. Finn cannot swim (he sinks). |

### Barnaby's Combat Identity

Barnaby is a **close-range/elemental fighter**. His fire breath is powerful but short-ranged, forcing him to get close. His tail whip provides knockback for crowd control. His charge dash is a gap-closer and escape tool. His wall-cling and glide give him unmatched mobility in platformer sections. In boss fights, Barnaby's challenge is aggression — closing distance safely and exploiting openings.

**Upgrades (acquired through story progression):**

| Upgrade | When Acquired | Effect |
|---------|--------------|--------|
| Fire Breath (base) | Available from reunion (Chapter 3) | Short-range fire puff, 1 damage |
| Flame Burst | Learned from Sorrel (Chapter 7) | Charged fire, area damage |
| Hardened Scales | Windhollow Sanctuary gift (Chapter 6) | Reduces damage taken by 1 HP from all sources (minimum 1) |
| Extended Glide | Practiced during Windhollow glide section (Chapter 6) | Glide duration increased from 2 to 3 seconds |
| Guardian Flare | True ending only — after Heartfire Gem absorption | Cosmetic: fire turns green. No gameplay change (story reward). |

---

## Character-Switching Schedule

The game alternates between characters to ensure variety and to create narrative moments where each character is alone and must rely on their own strengths.

| Chapter | Primary Character | Companion | Solo Sections | Reasoning |
|---------|------------------|-----------|---------------|-----------|
| 1 — Pawsville | Finn | None | Finn only | Barnaby is missing; player learns Finn's base moveset |
| 2 — Mosshide Cave | Finn | None | Finn only | First platformer; Finn's slingshot teaches ranged combat |
| 3 — Briarwood Forest | Finn | Barnaby (after reunion) | Finn solo (campsite, boss) | Reunion is the emotional payoff; companion introduced |
| 4 — Riverbend Village | Finn | Barnaby | Barnaby solo (rapids) | First Barnaby gameplay; tests swimming and wall-cling |
| 5 — Glimmer Caverns | Barnaby | Finn | Barnaby lead (caverns), Finn solo (escape) | Barnaby's fire is essential for dark caverns; separation creates tension |
| 6 — Windhollow Heights | Finn | Barnaby | Barnaby solo (glide section) | Finn leads gauntlet; Barnaby's glide gets its showcase |
| 7 — Thornmire Swamp | Barnaby | None | Barnaby solo (entire chapter), Finn solo (cell) | Barnaby's defining test; learns he's a Guardian alone |
| 8 — Vesper's Keep | Both | Both | Finn solo (escape), Barnaby solo (infiltration) | Both characters get spotlights, then unite for the finale |

**Switching mechanic:** Character switching is handled at the **scene level**. When the story dictates a switch, a brief cutscene plays (fade to black, dialogue line, fade in with new character). The player does not manually switch characters during gameplay — the game controls when switches happen.

**Companion behavior:** When a companion is present (using the GB Studio companion plugin), the inactive character follows the active one at a fixed distance. The companion:
- Follows 2 tiles behind the active character
- Stops when the active character stops
- Cannot be hit by enemies (they are non-collidable)
- May have scripted reactions during cutscenes (Barnaby perks up when fire is mentioned, Finn points at clues)
- Does NOT participate in combat (except scripted boss fight moments)

---

## Enemy Types — AI Behavior and Patterns

### Standard Enemies (Top-Down)

| Enemy | Area | HP | Damage | Behavior | Weakness |
|-------|------|----|--------|----------|----------|
| Forest Slime | Briarwood | 2 | 1 | Hops toward player at fixed intervals. Predictable, slow. Large variant splits into two small slimes on first hit. | Any attack. Slingshot can hit from safe range. |
| Thorn Sprite | Briarwood, Windhollow | 2 | 1 (projectile) | Stationary. Fires thorn projectile every 2 seconds in the player's direction. Cannot be moved. | Any attack. Must approach or hit with slingshot. Barnaby's fire burns them instantly. |
| Bog Frog | Thornmire | 3 | 1 (tongue) | Sits in water, tongue-strikes when player is within 4 tiles. Hops to a new position after 3 attacks. | Fire breath evaporates the water around them, forcing them onto land where they're slow and vulnerable. |
| Gray Warden | Thornmire, Keep | 4 | 2 (staff) | Patrols a set route. Turns toward player when in detection range (5 tiles). Attacks with a lunging staff strike. Some can be avoided entirely via stealth. | Staff has a long wind-up (1 second). Attack from behind for double damage. Slingshot staggers them, interrupting attacks. |
| Heartfire Sentry | Keep | 3 | 1 (bolt) | Patrols a set route. Fires a heartfire bolt every 3 seconds when player is in line of sight. Bolt travels in a straight line. | Slingshot destroys them in 3 hits. Barnaby's fire overloads their core in 2 hits. Avoid line of sight to bypass. |

### Standard Enemies (Platformer)

| Enemy | Area | HP | Damage | Behavior | Weakness |
|-------|------|----|--------|----------|----------|
| Cave Beetle | Mosshide, Glimmer | 1 | 1 | Walks back and forth on a platform. Charges when player is on the same platform and within 6 tiles. | Any attack from above (jump on) or slingshot. Charges into walls and stuns itself if dodged. |
| Cave Bat | Mosshide, Glimmer | 1 | 1 | Hangs from ceiling. Drops and swoops in an arc when player passes beneath. Returns to ceiling after one swoop. | Slingshot while hanging. Can be jumped on mid-swoop (tight timing). |
| River Snapper | Riverbend rapids | — | 1 | Leaps from water in a fixed arc at fixed intervals. Cannot be defeated. | Avoidance only. Arcs are telegraphed by a bubble trail 0.5 seconds before the leap. |
| Crystal Spider | Glimmer | 2 | 1 | Clings to walls. Drops onto player's position when directly above. Fast horizontal run after landing. | Fire breath while on wall. Slingshot to knock off wall. Dodge the drop, then attack on the ground. |
| Gale Hawk | Windhollow | 2 | 1 | Circles above. Swoops diagonally toward player. Flap creates a wind-gust pushback after swooping. | Slingshot during the hover before a swoop. Cannot be hit during the swoop itself. Time shots between gusts. |
| Will-o'-Wisp | Thornmire | — | 1 | Drifts along a fixed path. Cannot be defeated or interacted with. | Avoidance only. Path is visible (faint trail). Briefly flares brighter before changing direction. |

---

## Combat Pacing and Feel

**Design philosophy:** Combat in Pawsville should feel like early Zelda — deliberate, readable, and satisfying. Every enemy has a clear tell before attacking. Every attack from the player feels impactful (screen shake on hit, brief freeze-frame on the final blow). The game never overwhelms the player with more than 3–4 enemies on screen at once.

**Top-down combat flow:**
1. Player spots enemy (distinct visual, animation idle)
2. Enemy telegraphs attack (wind-up animation, 0.5–1 second)
3. Player chooses: dodge, attack, or reposition
4. Player attacks during enemy recovery window
5. Repeat until enemy is defeated

**Platformer combat flow:**
1. Enemies are visible before they're threats (placed with clear sight lines)
2. Platforming and combat intermix — jump over a gap, dodge a bat, land on a beetle
3. Fire breath / slingshot mid-jump is responsive and rewarding
4. Momentum-based play: dashing through a line of beetles, gliding over a gauntlet of snappers

**Difficulty curve:**

| Chapter | Combat Intensity | New Mechanics Introduced |
|---------|-----------------|------------------------|
| 1 | None (no combat) | Movement, interaction, investigation |
| 2 | Low | Slingshot, basic platforming, cave beetle/bat patterns |
| 3 | Low-Medium | Boss fight (Grick), companion, fire breath (Barnaby), environmental puzzles |
| 4 | Medium | Barnaby solo platforming, swimming, wall-cling, river snappers |
| 5 | Medium | Barnaby-lead combat, crystal spiders, light puzzles, Crystal Golem boss |
| 6 | Medium-High | Wind mechanics, Gale Hawks, mini-boss, timed platforming |
| 7 | High | Barnaby solo against tougher enemies, stealth elements, Bog Shade boss |
| 8 | High | Stealth, dual-character boss fights, Heartfire Sentries, final boss |

---

## Puzzle Design Guidelines

Puzzles serve three purposes: pacing (slow the player down between action), world-building (interact with the environment in meaningful ways), and character-showcasing (use each character's unique abilities).

### Puzzle Types

| Type | Description | Example |
|------|-------------|---------|
| **Switch / Trigger** | Hit a switch to open a gate, raise a platform, or activate a mechanism. | Slingshot three crystal switches in Mosshide Cave to open the exit. |
| **Push Block** | Push a crate, log, or stone onto a pressure plate or into a gap. | Push logs across a stream in Briarwood to create a crossing. |
| **Light / Fire** | Use Barnaby's fire to light torches, activate crystals, or burn obstacles. | Light four crystals in Glimmer Caverns to redirect a beam and open a sealed door. |
| **Environmental** | Use the environment to progress. Wind, water, and terrain as puzzle elements. | Jam windmill gears in a specific order to create a safe path through blade obstacles. |
| **Investigation** | Search a room for clues, combine information, interact with objects in the right order. | Museum puzzle: examine the insignia, cross-reference with newspaper, identify the Gilded Menagerie. |
| **Stealth** | Avoid detection by patrolling enemies. Use distractions and timing. | Finn's escape from Vesper's Keep: avoid Gray Warden patrols, use slingshot to break a pot and lure a guard away. |

### Puzzle Difficulty Curve

| Chapter | Puzzle Complexity | Notes |
|---------|------------------|-------|
| 1 | Tutorial | One-step puzzles. Museum investigation is guided. |
| 2–3 | Simple | Two-step puzzles (hit switch, then cross). Barnaby fire puzzles introduced with clear visual cues. |
| 4–5 | Moderate | Multi-step puzzles. Crystal beam redirection. Sequence-dependent push blocks. |
| 6 | Moderate-Hard | Windmill gear sequences. Timing-based wind puzzles. |
| 7–8 | Hard | Stealth puzzles. Multi-room solutions. Optional puzzles for Heartfire Gems are the hardest. |

---

## Progression System

There is no XP or leveling system. Progression is **ability-gated**: new abilities acquired through story events open new options in combat and exploration.

### Finn Progression

| Point in Game | New Ability | What It Unlocks |
|---------------|-------------|-----------------|
| Chapter 1 | Base moveset (walk, interact) | Exploration of Pawsville |
| Chapter 2 | Slingshot + Charged Shot | Ranged combat, switch puzzles, breakable walls |
| Chapter 4 | Steel Pellets + Lantern | Cracked wall destruction, dark area navigation |
| Chapter 6 | Quick Pouch | Faster fire rate for tougher enemies |

### Barnaby Progression

| Point in Game | New Ability | What It Unlocks |
|---------------|-------------|-----------------|
| Chapter 3 | Fire Breath + Tail Whip + Wall Cling + Glide | Full combat and mobility kit |
| Chapter 4 | Swimming | Water traversal (river rapids and beyond) |
| Chapter 6 | Extended Glide + Hardened Scales | Longer glide for wider chasms; damage reduction |
| Chapter 7 | Flame Burst | Area-of-effect fire attack for groups |

### Backtracking

The game is **linear** (chapter-to-chapter progression with no free backtracking during the story). However, after completing the game, the player unlocks **Free Roam** mode, which allows revisiting any area to collect missed Dragon Scales and Heartfire Gems. This is necessary for players pursuing the true ending who missed gems on their first pass.

---

## Companion System Details

When a companion is present, the following rules apply:

1. **Following distance:** 2 tiles behind the active character, matching their facing direction.
2. **Pathfinding:** The companion follows the player's path exactly (breadcrumb trail), not direct line. This prevents the companion from walking through walls or off cliffs.
3. **Scene transitions:** Companion auto-teleports to the player's position when entering a new scene.
4. **Interaction:** The companion has idle animations contextual to the environment (Barnaby sniffs flowers in the park, Finn adjusts his satchel in caves). These play randomly when the player stands still for 3+ seconds.
5. **Scripted moments:** At specific trigger points, the companion plays a brief animation or one-line dialogue (Barnaby: "Finn, look!" when near a secret).
6. **No collision:** The companion does not collide with enemies, projectiles, or the player. They are visual and narrative only.

---

## Input Reference (D-Pad Only)

| Button | Top-Down | Platformer | Menu |
|--------|----------|------------|------|
| D-pad | Move (8-dir) | Move (left/right), climb (up/down on ladder) | Navigate cursor |
| A | Interact / Pick Up-Throw / Tail Whip (Barnaby) | Jump / Glide (Barnaby, hold) / Wall Jump | Confirm |
| B | Slingshot (Finn) / Fire Breath (Barnaby) | Slingshot / Fire Breath | Cancel / Back |
| Start | Pause menu | Pause menu | Close menu |
| Select | Inventory | Inventory | — |
