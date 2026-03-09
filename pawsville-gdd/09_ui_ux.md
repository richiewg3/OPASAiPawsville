# 09 — UI & UX

All UI elements are rendered using GBC background tiles. The UI palette occupies **background palette slot 8** (the last slot), leaving slots 1–7 for level art. All UI elements must be designed within this single 4-color palette.

**GBC Screen Resolution:** 160×144 pixels (20×18 tiles)

---

## UI Palette

**Background Palette Slot 8 — UI**

| Slot | Role | Hex | Color |
|------|------|-----|-------|
| 0 | UI background / transparency | `#101020` | Near-black (dark navy) |
| 1 | Text / icons (primary) | `#F8F8F8` | White |
| 2 | Borders / secondary elements | `#7888A0` | Steel blue-gray |
| 3 | Highlights / active selection | `#F8C838` | Gold-yellow |

This palette provides clean readability against dark backgrounds, with gold highlights drawing the eye to selected items and important information.

---

## HUD Layout — Top-Down Scenes

The HUD in top-down scenes is minimal to preserve screen real estate. It appears as a thin bar at the top of the screen.

```
┌────────────────────────────────────┐
│ ♥♥♥      [COMPASS]        SC:23   │  ← HUD bar (1 tile high = 8px)
├────────────────────────────────────┤
│                                    │
│                                    │
│          GAME WORLD                │
│          (19 tiles visible)        │
│                                    │
│                                    │
│                                    │
│                                    │
│                                    │
│                                    │
│                                    │
│                                    │
│                                    │
│                                    │
│                                    │
│                                    │
│                                    │
└────────────────────────────────────┘
```

**Elements (left to right):**

| Element | Position | Size | Description |
|---------|----------|------|-------------|
| Health hearts | Top-left | 3 hearts (24×8 px) | Three hearts. Full heart = 2 HP. Half heart = 1 HP. Empty heart = 0 HP. Hearts are white (full), gray (half — one half filled, one half gray), or outlined (empty). |
| Compass | Top-center | 8×8 px | Finn's compass. Small arrow rotates to point toward the current objective. Only visible when Finn is the active character and has the compass in inventory. Placeholder dot when Barnaby is active. |
| Dragon Scale counter | Top-right | "SC:" + 2-digit number | Current Dragon Scale count. Gold text for the number. |

**HUD visibility:** The HUD is always visible in top-down scenes. It does not obscure gameplay — the playable area begins one tile below the HUD bar.

---

## HUD Layout — Platformer Scenes

Platformer scenes use a similar top-bar HUD but replace the compass with a boss HP bar during boss fights.

### Standard Platformer HUD

```
┌────────────────────────────────────┐
│ ♥♥♥                       SC:23   │  ← HUD bar (1 tile high)
├────────────────────────────────────┤
│                                    │
│          PLATFORMER LEVEL          │
│          (17 tiles visible)        │
│                                    │
└────────────────────────────────────┘
```

Same layout as top-down, minus the compass (compass does not function in side-scrolling scenes).

### Boss Fight HUD

```
┌────────────────────────────────────┐
│ ♥♥♥   [BOSS ████████░░░░] SC:23   │  ← HUD bar (1 tile high)
├────────────────────────────────────┤
│                                    │
│            BOSS ARENA              │
│                                    │
└────────────────────────────────────┘
```

| Element | Position | Size | Description |
|---------|----------|------|-------------|
| Boss HP bar | Top-center | 64×6 px | Horizontal bar. Gold fill = remaining HP. Dark fill = lost HP. Steel border. No numeric display — just the bar. Appears when a boss fight begins, disappears when the boss is defeated. |

---

## Health Display Details

### Heart Rendering

Each heart is an 8×8 tile with four states:

| State | Appearance | HP Value |
|-------|------------|----------|
| Full | Solid white heart shape | 2 HP |
| Half | Left half white, right half gray outline | 1 HP |
| Empty | Gray outline only | 0 HP |
| Flashing | Alternates full/empty rapidly | Low health warning (1 HP remaining total) |

When the player takes damage, the affected heart flashes three times before settling into its new state. A brief screen flash (2 frames of inverted palette) accompanies damage.

### Character Indicator

When Barnaby is the active character, a small Barnaby icon (8×8, green) appears to the left of the hearts. When Finn is active, a small Finn icon (8×8, yellow) appears. This is the only visual indicator of which character is currently controlled.

---

## Dialogue Box

Dialogue boxes appear at the bottom of the screen, overlaying the game world. The game world continues to render behind the box but gameplay is paused.

```
┌────────────────────────────────────┐
│                                    │
│          GAME WORLD                │
│          (visible but paused)      │
│                                    │
│                                    │
│                                    │
│                                    │
│                                    │
│                                    │
│                                    │
│                                    │
├────────────────────────────────────┤
│ BARNABY                            │  ← Speaker name (gold text)
│ I'm not scared. ...Okay,          │  ← Line 1 (white text)
│ I'm a little scared.          [▼] │  ← Line 2 + advance indicator
└────────────────────────────────────┘
```

| Element | Description |
|---------|-------------|
| **Box background** | Near-black (#101020) with steel-blue border (1px) |
| **Speaker name** | Gold-yellow (#F8C838), uppercase, top of box |
| **Dialogue text** | White (#F8F8F8), up to 2 lines, 18 characters per line maximum |
| **Advance indicator** | Small gold triangle (▼) in bottom-right corner, pulses to signal "press A" |
| **Text speed** | Characters appear one at a time (typewriter effect), ~4 characters per frame (~15 chars/second). Pressing A during typewriter fills the current box instantly. Pressing A when box is full advances to the next box. |

**Box height:** 3 tiles (24 pixels) — speaker name line + 2 text lines.

---

## Inventory Screen

Opened with the Select button. Full-screen overlay. Pauses gameplay.

```
┌────────────────────────────────────┐
│           SATCHEL                  │  ← Title (gold)
├────────────────────────────────────┤
│                                    │
│  [SLINGSHOT]  [LANTERN]           │  ← Key items row 1
│  [STEEL PEL]  [QUICK P.]         │  ← Key items row 2
│  [COMPASS  ]  [CHARM  ]          │  ← Key items row 3
│                                    │
├────────────────────────────────────┤
│  Health Berry    x3               │  ← Consumables
│  Pep Berry       x1               │
├────────────────────────────────────┤
│  Dragon Scales: 23                │  ← Currency
│  Heartfire Gems: 7/12            │  ← Collectible progress
├────────────────────────────────────┤
│  [B] Close                        │  ← Controls hint
└────────────────────────────────────┘
```

**Layout:**
- **Title:** "SATCHEL" in gold text, centered.
- **Key Items:** Grid of 2 columns × 3 rows. Each key item is displayed as an 8×8 icon + abbreviated name. Items not yet acquired show as empty slots (gray dash). Cursor highlights the selected item in gold. Pressing A on a key item shows a one-line description at the bottom of the screen.
- **Consumables:** List format. Item name + quantity. Selecting a Health Berry and pressing A uses it (if not at full HP).
- **Collectible Counters:** Dragon Scale total and Heartfire Gem progress (X/12).
- **Controls:** "B to close" hint at the bottom.

**Character-specific behavior:**
- When Barnaby is the active character, the title reads "BARNABY'S POUCH" and only shows items Barnaby can use (Health Berries, Pep Berries, Sorrel's Charm). Key items specific to Finn (Slingshot, Lantern, Steel Pellets, Quick Pouch) are grayed out with "Finn only" text.

---

## Pause Menu

Opened with the Start button. Overlays the game world.

```
┌────────────────────────────────────┐
│           PAUSED                   │  ← Title (gold)
├────────────────────────────────────┤
│                                    │
│       ► Resume                     │
│         Map                        │
│         Controls                   │
│         Options                    │
│                                    │
└────────────────────────────────────┘
```

| Option | Function |
|--------|----------|
| **Resume** | Close pause menu, return to gameplay |
| **Map** | Display a simplified map of the current area showing visited scenes and the player's location. Text labels for each scene. No minimap during gameplay — this is the only map access. |
| **Controls** | Display a one-screen button reference (D-pad: Move, A: Jump/Interact, B: Attack, Start: Pause, Select: Satchel). Adjusts based on active character. |
| **Options** | Text speed (Slow / Normal / Fast), Sound (On / Off). Two options only. GBC games keep settings minimal. |

**Cursor:** Gold arrow (►) next to selected option. D-pad up/down to navigate. A to confirm. B or Start to close.

---

## Map Screen

Accessible from the Pause menu. Full-screen display.

```
┌────────────────────────────────────┐
│         BRIARWOOD FOREST           │  ← Current area name (gold)
├────────────────────────────────────┤
│                                    │
│    [Campsite]──[Path 1]           │
│                   │                │
│              [Path 2]              │
│                   │                │
│             [Clearing]             │
│                                    │
│    ★ = You are here               │
│                                    │
├────────────────────────────────────┤
│  [B] Back                          │
└────────────────────────────────────┘
```

- Each scene is a labeled box connected by lines.
- Visited scenes are white text. Unvisited scenes are gray text with "???" labels.
- The player's current location is marked with a gold star (★).
- The map only shows the current area, not the full world. The world overview is the compass direction.

---

## Shop Interface

Shops use a specialized version of the dialogue box system.

```
┌────────────────────────────────────┐
│                                    │
│      LAUREL'S STORE                │
│                                    │
│                                    │
│   (Laurel sprite behind counter)   │
│                                    │
│                                    │
├────────────────────────────────────┤
│ ► Health Berry     3 SC            │
│   Pellet Pack      1 SC            │
│                                    │
│ Dragon Scales: 23      [B] Exit   │
└────────────────────────────────────┘
```

- **Item list:** Left-aligned item names, right-aligned prices in Dragon Scales (SC).
- **Cursor:** Gold arrow. D-pad to navigate. A to purchase. B to exit.
- **Insufficient funds:** If the player tries to buy with insufficient scales, the shopkeeper says a brief line ("Not enough scales, dear.") and the selection flashes red.
- **Purchase confirmation:** Item name flashes gold, a brief chime plays, scale count updates.

---

## Screen Transitions

| Transition Type | Used When | Visual |
|-----------------|-----------|--------|
| **Fade to black** | Scene changes, chapter transitions, entering/exiting buildings | Screen dims to black over 0.5 seconds, loads new scene, fades in over 0.5 seconds. |
| **Instant** | Moving between connected outdoor scenes (same area) | Crossfade or hard cut depending on GB Studio scene transition settings. |
| **Wipe** | Entering a platformer scene from a top-down scene (mode switch) | Horizontal wipe left-to-right over 0.3 seconds. Signals a mode change to the player. |
| **Flash** | Taking damage, defeating a boss, Heartfire Gem collection | 2-frame white flash (palette swap to all-white, then restore). |

---

## Font

**Primary font:** GB Studio's built-in variable-width font system, using a custom font based on the GBC's 8×8 tile grid.

**Recommended font style:** Clean, rounded, sans-serif. Inspired by the Pokémon Red/Blue dialogue font — highly readable at 8×8, friendly character. Lowercase supported.

**Character set:** A–Z, a–z, 0–9, basic punctuation (. , ! ? ' " - : ;), ellipsis (...), heart symbol (♥), arrow symbols (► ▼).

**Text colors:**
- Standard dialogue: White (#F8F8F8)
- Speaker names: Gold (#F8C838)
- System messages / hints: Steel blue-gray (#7888A0)
- Highlighted keywords in dialogue: Gold (#F8C838)

---

## UX Principles

1. **Never lock the player without clear instruction.** Every puzzle room has at least one interactive element that provides a hint. Every locked gate has a visible switch.

2. **Confirm destructive actions.** Purchasing items shows the price before committing. Using a Pep Berry shows "Use Pep Berry? Yes / No" confirmation since they are rare.

3. **Respect the player's time.** Text is skippable (A to fill, A to advance). Cutscenes can be fast-forwarded by holding A (text fills instantly and advances automatically). Cutscenes cannot be skipped entirely — story is core to the experience, but pacing respects replays.

4. **Visual consistency.** The UI palette never changes. The dialogue box always appears in the same position. The HUD always occupies the same space. Predictability builds comfort.

5. **Accessibility.** No color-only information. Health states are distinguished by shape (full/half/empty hearts), not just color. Boss HP bars have a visible border that distinguishes "full" from "empty" regardless of color perception. All interactive objects have a non-color tell (sparkle animation, bounce, or distinct shape).
