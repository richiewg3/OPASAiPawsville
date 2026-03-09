# 10 — Audio Direction

---

## GB Studio Audio System

GB Studio 4.x uses the **hUGETracker** format for music and supports the Game Boy's four hardware audio channels:

| Channel | Type | Use |
|---------|------|-----|
| **CH1 — Pulse A** | Square wave with sweep | Melody, lead lines |
| **CH2 — Pulse B** | Square wave (no sweep) | Harmony, counter-melody, secondary leads |
| **CH3 — Wave** | Custom 4-bit waveform | Bass, pads, atmospheric tones |
| **CH4 — Noise** | Noise generator | Percussion, sound effects |

**Constraints:**
- Only one music track plays at a time. Tracks crossfade is not supported — use instant switches or brief silence.
- Sound effects temporarily steal a channel from the music. Design SFX to use CH4 (noise) whenever possible to minimize melody disruption. Short SFX on CH1/CH2 should be under 0.2 seconds.
- Maximum track length is limited by ROM space — aim for 30–90 second loops per track.
- All audio is mono (single speaker).

---

## Overall Music Identity

**Inspiration:** The warmth of early Pokémon town themes, the gentle adventure of Kirby's Dream Land, and the emotional specificity of Link's Awakening's score. Every track should feel like it was written for THIS game — melodic, hummable, and emotionally precise.

**Melodic approach:** Each major character and location has a **motif** — a short melodic phrase (4–8 notes) that recurs in different arrangements. This creates musical continuity as the game progresses.

### Core Motifs

| Motif | Notes (Approximate) | Used In |
|-------|---------------------|---------|
| **Finn's Theme** | Bright, ascending — starts low, climbs with curiosity. Think: a question mark turned into music. Major key, slightly syncopated. | Pawsville, Finn solo scenes, normal ending |
| **Barnaby's Theme** | Warm, bouncy — a waddle of a melody. Simple, sweet, with a brave undertone. Short phrases, like someone humming while walking. | Barnaby solo scenes, reunion moments, true ending |
| **Friendship Theme** | Finn's and Barnaby's motifs interwoven — Finn's ascending line answered by Barnaby's bouncy reply. Harmonized when together. | Companion scenes, hilltop conversations, ending credits |
| **Vesper's Theme** | Elegant, descending — a waltz that slowly loses its rhythm. Beautiful but unsettling. Minor key with chromatic tension. | Vesper's Keep, Vesper confrontation, Gilded Menagerie references |
| **Guardian Theme** | Ancient, resonant — a low, sustained note rising into a soaring, simple line. Sparse. Powerful in its simplicity. | Sorrel's revelation, heartfire moments, true ending climax |

---

## Track List — Area by Area

### Pawsville (Chapter 1)

| Track ID | Scene | Mood | Direction |
|----------|-------|------|-----------|
| `mus_pawsville_morning` | Finn's house, town square, store | Warm, cozy, safe. A gentle morning. | Soft pulse melody (Finn's motif), light wave bass, minimal percussion. Tempo: ~100 BPM. Key: C major. Feels like waking up on a Saturday. |
| `mus_pawsville_worried` | After discovering the robbery | The same melody as `pawsville_morning`, but with the bass shifted to minor and the rhythm slightly halting. | Same motif, minor reharmonization. Pulse melody plays in a lower octave. Percussion stripped back to soft clicks. Tempo: ~90 BPM. The safety is gone. |
| `mus_investigation` | Museum puzzle, park exploration | Curious, focused, a little tense. | Finn's motif fragmented — played as short question phrases. Staccato pulse notes. Light tapping percussion. Tempo: ~110 BPM. Key: F major. Puzzle-solving music. |

### Mosshide Cave (Chapter 2)

| Track ID | Scene | Mood | Direction |
|----------|-------|------|-----------|
| `mus_mosshide_cave` | All cave platformer scenes | Underground wonder. Dark but not threatening — the moss makes it magical. | Echoey wave channel pads (low, sustained tones simulating cave ambiance). Pulse melody is sparse, playing simple ascending phrases. Percussion: soft dripping rhythm (noise channel). Tempo: ~85 BPM. Key: D minor. |

### Briarwood Forest (Chapter 3)

| Track ID | Scene | Mood | Direction |
|----------|-------|------|-----------|
| `mus_briarwood_forest` | Forest paths (post-reunion, companion active) | Adventurous, warm, forward-moving. The journey has begun. | Friendship motif in full — Finn's line on CH1, Barnaby's on CH2, wave bass walking underneath. Light snare-like percussion. Tempo: ~120 BPM. Key: G major. This is the "adventure has started" track. |
| `mus_boss_grick` | Grick boss fight | Comically threatening. Big and clumsy. | Heavy bass stomps on the wave channel. Pulse melody plays a bumbling, off-kilter march. Noise channel: big drum hits on downbeats. Tempo: ~130 BPM. Key: Bb major (slightly awkward key choice = slightly awkward villain). |

### Riverbend Village (Chapter 4)

| Track ID | Scene | Mood | Direction |
|----------|-------|------|-----------|
| `mus_riverbend_village` | Docks, inn, market | Busy, lively, a little world-weary. A working village by the water. | Steady pulse rhythm simulating waves. CH1 plays a lilting, folk-like melody. CH2 provides rhythmic chords. Wave channel: deep bass, steady. Tempo: ~115 BPM. Key: A major. |
| `mus_river_rapids` | River rapids platformer (Barnaby solo) | Exciting, urgent, splashy. | Fast tempo. Barnaby's motif played double-time on CH1. CH2 provides rapid arpeggios. Wave bass is deep and driving. Noise: constant rushing (white noise filtered to sound like water). Tempo: ~150 BPM. Key: E minor. |

### Glimmer Caverns (Chapter 5)

| Track ID | Scene | Mood | Direction |
|----------|-------|------|-----------|
| `mus_glimmer_caverns` | Crystal cavern exploration | Beautiful, shimmering, mysterious. Wonder tinged with unease. | Crystalline arpeggios on CH1 and CH2 (high-pitched pulse waves, rapidly alternating). Wave channel plays a low, slow melody — the Guardian motif hinted at but not fully formed. Minimal percussion — occasional chime-like noise hits. Tempo: ~95 BPM. Key: Eb major. |
| `mus_holding_chamber` | Dragon cages discovery | Quiet horror. The beauty of the caverns vs. the cruelty of the cages. | All channels drop to minimal. A single sustained wave note. Then Vesper's motif plays slowly on CH1, low register. No percussion. Tempo: free / ~60 BPM. Key: C minor. |
| `mus_boss_crystal_golem` | Crystal Golem boss fight | Ancient, monumental, relentless. A force of nature, not a villain. | Deep wave bass in rhythmic stomps. CH1 plays a slow, heavy descending line (like stones falling). CH2 provides grinding dissonance. Noise: deep impacts on beat. Tempo: ~100 BPM. Key: F minor. Feels like fighting a mountain. |
| `mus_cavern_escape` | Finn's solo escape from collapsing caverns | Desperate, racing, heart-pounding. | Fastest track in the game. CH1: rapid descending scales. CH2: urgent repeating note (alarm-like). Wave: driving bass. Noise: constant rumble. Tempo: ~170 BPM. Key: D minor. |

### Windhollow Heights (Chapter 6)

| Track ID | Scene | Mood | Direction |
|----------|-------|------|-----------|
| `mus_windhollow_sanctuary` | Sanctuary, NPC interactions | Hopeful, open, breezy. A moment of peace after the caverns. | Friendship motif played gently — CH1 melody is light and airy, CH2 provides soft harmonics. Wave bass is warm and sustained. Noise: soft wind-like hiss. Tempo: ~105 BPM. Key: D major. |
| `mus_windmill_gauntlet` | Windmill platformer levels | Energetic, breezy, rhythmic. Moving with the wind. | Driving pulse rhythm with a swing feel. CH1: bright, bouncing melody. CH2: rhythmic eighth-note chords. Wave: bass that follows the melody in octaves. Noise: snappy percussion. Tempo: ~140 BPM. Key: A major. |
| `mus_hilltop` | Finn and Barnaby's conversation before Thornmire | Quiet, intimate, emotionally exposed. | Friendship motif played at its slowest and simplest. CH1 only — solo melody line, no accompaniment. Then CH2 joins halfway through (Barnaby's response). Wave: a single held note, like a breath. No percussion. Tempo: ~70 BPM. Key: G major. This is the emotional heart of the soundtrack. |

### Thornmire Swamp (Chapter 7)

| Track ID | Scene | Mood | Direction |
|----------|-------|------|-----------|
| `mus_thornmire_swamp` | Swamp exploration (Barnaby solo) | Dark, lonely, atmospheric. Barnaby is alone and scared. | Minimal. Wave channel plays low, sustained, slightly detuned tones (swamp ambiance). CH1 plays Barnaby's motif in a minor key, slowed down, with long pauses between phrases. Noise: occasional frog-like chirps, dripping. Tempo: ~75 BPM. Key: Bb minor. The loneliest track in the game. |
| `mus_sorrel_houseboat` | Old Sorrel's houseboat | Warm but ancient. A pocket of safety in the dark. | Wave channel plays a gentle, rocking bass (like a boat). CH1: simple, old-sounding melody — folk-like, pentatonic. CH2: Guardian motif hinted underneath. No percussion. Tempo: ~85 BPM. Key: G minor → G major (shifts to major when Sorrel gives the charm). |
| `mus_boss_bog_shade` | Bog Shade boss fight | Oppressive, heavy, rising to desperate. | Low-frequency wave drones. CH1: Barnaby's motif fighting to be heard through dissonant interference. CH2: rhythmic stabs, like something thrashing in water. Noise: splashing, crashing. Tempo: ~110 BPM, accelerates to ~130 in Phase 2. Key: Eb minor. |

### Vesper's Keep (Chapter 8)

| Track ID | Scene | Mood | Direction |
|----------|-------|------|-----------|
| `mus_keep_stealth` | Finn's escape, lower halls | Tense, quiet, pulse-pounding. Stealth. | Very sparse. CH1: occasional short staccato notes (footsteps). Wave: a low, ominous sustained tone. Noise: heartbeat rhythm (soft, regular thuds). Tempo: ~90 BPM. Key: C minor. |
| `mus_keep_infiltration` | Barnaby's drainage tunnel approach | Determined, dark, building momentum. | Barnaby's motif in minor key, but played with increasing confidence. CH2 joins with counter-melody. Wave: rising bass. Noise: water dripping, building to a march. Tempo: ~100 BPM → ~120 BPM. Key: D minor. |
| `mus_menagerie` | Finding Pip and the caged dragons | Sorrowful, then hopeful. | Vesper's waltz motif, slowed and broken — a music box running down. When Barnaby opens the cages, the melody shifts to Guardian theme fragments. Tempo: ~65 BPM → ~95 BPM. Key: Ab minor → Ab major. |
| `mus_boss_vex` | Vex boss fight | Fast, clever, cat-and-mouse. | Quick, darting melody on CH1 — lots of staccato and chromatic runs. CH2: sharp chord stabs. Wave: tense bass. Noise: rapid snare-like hits. Tempo: ~145 BPM. Key: E minor. |
| `mus_boss_grick_vex` | Grick & Vex rematch | Chaotic, comedic, hectic. | `mus_boss_grick` and `mus_boss_vex` motifs crashing into each other. Deliberately messy — two melodies fighting for dominance. Tempo: ~140 BPM. Key: switches between Bb and E (disorienting). |
| `mus_vesper_confrontation` | Vesper's speech before the final fight | Grand, cold, tragic. | Vesper's waltz in full — elegant, sweeping, performed with grandeur. CH1: soaring melody. CH2: waltz accompaniment. Wave: deep, resonant bass. Noise: none. Tempo: ~90 BPM (waltz time). Key: F minor. Beautiful and heartbreaking. |
| `mus_final_boss_p1` | Final boss Phase 1 (Finn vs. Extractor) | Desperate, mechanical, rhythmic. | Machine-like rhythms. CH1: Finn's motif, urgent and ascending. CH2: rhythmic alarm pattern. Wave: mechanical bass pulses. Noise: grinding, industrial. Tempo: ~135 BPM. Key: D minor. |
| `mus_final_boss_p2` | Final boss Phase 2 (Barnaby vs. Core) | Fierce, determined, fiery. | Barnaby's motif at full power — louder, stronger than ever heard before. CH2: Guardian motif emerging underneath. Wave: powerful bass. Noise: crackling fire-like noise. Tempo: ~140 BPM. Key: G minor. |
| `mus_final_boss_p3` | Final boss Phase 3 (Crystal Vesper) | Everything at once — epic, tragic, triumphant. | All motifs collide. Friendship theme as the backbone, with Vesper's waltz fragments intruding. Guardian theme swells during switch moments. The most complex track in the game. Tempo: ~130 BPM. Key: C minor → C major (shifts to major in the final stretch). |
| `mus_vesper_defeat` | Vesper collapses, Barnaby's warmth | Quiet. Broken. Then gentle. | Silence. Then Vesper's waltz, played on CH1 alone, slowly, like a dying breath. When Barnaby breathes fire on her hands, Guardian theme enters on wave channel — warm, low, sustained. No percussion. Tempo: free / ~60 BPM. Key: Ab major. |

### Endings

| Track ID | Scene | Mood | Direction |
|----------|-------|------|-----------|
| `mus_homecoming` | Return to Pawsville, celebration | Joyful, triumphant, warm. Coming home. | Pawsville morning theme, but now with all four channels — full, rich, celebratory. Finn's motif and Barnaby's motif played together. Tempo: ~120 BPM. Key: C major. |
| `mus_ending_normal` | Finn's room, compass, quiet night | Peaceful, reflective, content. | Friendship theme, very gentle. CH1 solo melody. Wave: warm held notes. Tempo: ~80 BPM. Key: G major. Fades out slowly. |
| `mus_ending_true` | Hilltop, heartfire awakening, Guardian reveal | Wonder, emotion, transcendence. | Guardian theme in full for the first and only time. All channels. Soaring, powerful, and deeply moving. When the heartfire erupts, the music crescendos. Tempo: ~100 BPM. Key: Eb major → G major (modulates up — the world brightening). |
| `mus_credits` | Credits roll | Warm, nostalgic, complete. | Medley of all major motifs — Finn's theme, Barnaby's theme, friendship theme, a gentle nod to Vesper's waltz (redemptive version), and ending on the Guardian theme. Tempo: varies. Keys: varies. 2–3 minute arrangement. |

---

## Sound Effects

All SFX should prioritize the **noise channel (CH4)** to minimize music disruption. Short SFX on pulse channels should not exceed 0.2 seconds.

### Player Actions

| SFX ID | Trigger | Channel | Description |
|--------|---------|---------|-------------|
| `sfx_slingshot_fire` | Finn fires slingshot | CH4 | Sharp snap — short, high-pitched noise burst. ~0.1s. |
| `sfx_slingshot_charged` | Finn releases charged shot | CH4 + CH1 | Deeper snap + brief ascending tone on CH1. ~0.15s. |
| `sfx_slingshot_hit` | Pellet hits target | CH4 | Solid thud — medium noise burst. ~0.1s. |
| `sfx_fire_breath` | Barnaby breathes fire | CH4 | Crackling hiss — noise sweep from high to low. ~0.3s. |
| `sfx_flame_burst` | Barnaby charged fire attack | CH4 + CH1 | Longer crackle + ascending pulse tone. ~0.4s. |
| `sfx_tail_whip` | Barnaby tail attack | CH4 | Quick whoosh — fast noise sweep. ~0.1s. |
| `sfx_charge_dash` | Barnaby charge dash | CH4 | Short burst + impact. ~0.2s. |
| `sfx_jump` | Either character jumps | CH4 | Soft bounce — brief mid-pitched noise. ~0.05s. |
| `sfx_land` | Either character lands | CH4 | Muted thump. ~0.05s. |
| `sfx_dash` | Finn dash | CH4 | Quick whoosh. ~0.1s. |
| `sfx_wall_cling` | Barnaby grabs wall | CH4 | Scraping click. ~0.1s. |
| `sfx_glide` | Barnaby glides | CH4 | Soft sustained wind (looping while glide is active). |
| `sfx_swim` | Barnaby swims | CH4 | Gentle splash — repeating while in water. |

### UI and Feedback

| SFX ID | Trigger | Channel | Description |
|--------|---------|---------|-------------|
| `sfx_text_advance` | A button to advance dialogue | CH4 | Soft click. ~0.03s. |
| `sfx_text_type` | Each character appearing in text box | CH4 | Tiny tick — rapid, at typing speed. ~0.02s per character. |
| `sfx_menu_move` | D-pad in menu | CH4 | Light blip. ~0.03s. |
| `sfx_menu_confirm` | A button in menu | CH1 | Short ascending two-note chime. ~0.1s. |
| `sfx_menu_cancel` | B button in menu | CH1 | Short descending two-note tone. ~0.1s. |
| `sfx_item_get` | Acquiring a key item or collectible | CH1 + CH2 | Triumphant ascending 4-note arpeggio. ~0.5s. Music pauses briefly. |
| `sfx_heartfire_gem` | Collecting a Heartfire Gem | CH1 + CH2 + CH3 | Extended shimmering tone — sustained, resonant, magical. ~1.0s. Music pauses. |
| `sfx_purchase` | Buying item at shop | CH1 | Cash register ding — two quick notes. ~0.15s. |
| `sfx_health_restore` | Using a health berry | CH1 | Gentle ascending 3-note phrase. ~0.3s. |

### Combat and World

| SFX ID | Trigger | Channel | Description |
|--------|---------|---------|-------------|
| `sfx_player_hurt` | Player takes damage | CH1 + CH4 | Discordant hit — sharp pulse + noise burst. ~0.2s. Brief screen flash accompanies. |
| `sfx_player_death` | Player HP reaches 0 | CH1 + CH2 | Descending, fading tone. ~0.5s. Music stops. |
| `sfx_enemy_hit` | Enemy takes damage | CH4 | Solid impact thud. ~0.1s. |
| `sfx_enemy_defeat` | Enemy defeated | CH4 | Pop/burst — enemy disappears. ~0.15s. |
| `sfx_boss_hit` | Boss takes damage | CH4 + CH1 | Heavy impact + brief flash tone. ~0.2s. |
| `sfx_boss_stagger` | Boss staggered/stunned | CH1 + CH4 | Grinding, wobbling tone. ~0.3s. |
| `sfx_boss_defeat` | Boss defeated (final hit) | All channels | Music stops. Sustained crash + triumphant rising tone. ~1.5s. |
| `sfx_explosion` | Extractor destruction, crystal shattering | CH4 | Extended noise burst, fading. ~0.8s. |
| `sfx_checkpoint` | Reaching a checkpoint lantern | CH1 | Gentle two-note chime. ~0.2s. |
| `sfx_door_open` | Opening a gate or door | CH4 | Grinding/sliding noise. ~0.3s. |
| `sfx_switch` | Activating a switch | CH4 + CH1 | Click + brief tone. ~0.15s. |
| `sfx_chest_open` | Opening a chest | CH1 + CH4 | Creak + ascending chime. ~0.3s. |
| `sfx_water_splash` | Falling into water / river snapper | CH4 | Splash noise burst. ~0.2s. |
| `sfx_wind_gust` | Wind pushing player (Windhollow) | CH4 | Extended whoosh — sustained noise, volume swells. ~0.5s. |
| `sfx_crystal_chime` | Crystal interactions (Glimmer Caverns) | CH1 | High-pitched bell tone. ~0.2s. |
| `sfx_heartfire_pulse` | Barnaby's heartfire glowing (cutscene) | CH3 | Low, warm, sustained wave tone. Loops. |

---

## Audio Mixing Notes

- **Music volume** should be at ~70% of maximum to leave headroom for SFX.
- **SFX volume** at 100% — they should punch through the music clearly.
- When a critical SFX plays (`sfx_item_get`, `sfx_heartfire_gem`, `sfx_boss_defeat`), music should pause momentarily (0.5–1.0 seconds) to let the SFX ring clearly, then resume.
- In Thornmire Swamp, consider reducing music volume further (~50%) and increasing ambient SFX presence to enhance the atmosphere of isolation.
- The final boss music across all three phases should be composed as a continuous suite — Phase 1 flows into Phase 2 flows into Phase 3 without silence between transitions.
