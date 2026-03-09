# 07 — Bosses

Every boss fight in Pawsville is designed around three principles:
1. **Readable patterns** — every attack is telegraphed clearly enough for a young player to learn.
2. **Story integration** — every boss fight advances the narrative and has an emotional purpose.
3. **Character showcase** — each fight highlights the active character's unique strengths.

---

## Boss 1: Grick — "The Big One"

**Chapter:** 3 — Briarwood Forest  
**Scene:** `briarwood_campsite_arena`  
**Scene Type:** Top-Down  
**Played As:** Finn  
**Role:** Tutorial boss. Teaches the player that boss fights have patterns, timing, and environmental interaction.

### Visual Description

The arena is the robber's campsite — a forest clearing ringed by thick trees. A campfire burns in the center. Mud patches cover the southwest and northeast corners. Fallen logs are scattered around the edges. Grick stands on the far side, massive and scowling, cracking his knuckles.

### Attack Patterns

**Phase 1 (100%–50% HP)**

| Attack | Telegraph | Pattern | Window |
|--------|-----------|---------|--------|
| **Bull Charge** | Grick lowers his head, digs his foot into the ground (1 second wind-up) | Charges in a straight line toward Finn's position at the moment of wind-up. If he hits a tree, he bounces off and is stunned for 2 seconds. | Stunned after hitting a tree — 2 seconds to land 2–3 slingshot hits. |
| **Haymaker** | Grick raises his right fist high (0.8 second wind-up) | Wide punch that hits a 90-degree arc in front of him. Short range (~2 tiles). | Dodge behind him during wind-up. 1 second recovery after the swing. |

*Grick alternates between Bull Charge and Haymaker. After every 2 charges, he taunts ("Stand still, kid!") which gives a free 1.5-second attack window.*

**Phase 2 (50%–0% HP)**

| Attack | Telegraph | Pattern | Window |
|--------|-----------|---------|--------|
| **Double Charge** | Same telegraph as Bull Charge | Charges, bounces off the first obstacle, and immediately charges again in a new direction. | Stunned after the SECOND charge hits a wall/tree — 2 seconds. |
| **Ground Slam** | Jumps into the air (brief shadow visible on ground) | Lands on Finn's position. Small shockwave on impact (~3 tile radius). | Move out of shadow area. 1.5 second recovery. |
| **Haymaker** (same as Phase 1) | — | — | — |

### Defeat Condition

Reduce Grick's HP to 0. Grick has **8 HP**. Slingshot pellets deal 1 damage. Charged shots deal 2 damage. Luring Grick into a mud patch slows him significantly, giving time for 3–4 free shots.

### Story and Emotional Purpose

This is Finn's first real fight. The player should feel like an underdog who wins through cleverness, not brute force. Grick is physically overwhelming, but Finn's slingshot and environmental awareness turn the arena into an advantage. The fight establishes that Finn wins by being smart.

### Intro Cutscene

Finn enters the campsite clearing. Grick is sitting by the fire, muttering.

**Grick:** "Okay, Grick, think. Vex went north. Or was it east? All the trees look—"
*(Spots Finn)*
**Grick:** "HEY! You're not supposed to be here! This is — this is official business!"
**Finn:** "Where's the dragon you stole? Where's Barnaby?"
**Grick:** "I don't know any Barnaby! And I didn't steal nothing! ...Okay, I stole a LITTLE. But it wasn't my idea!"
**Finn:** "Tell me where they went."
**Grick:** "You want answers? You gotta get through ME first, kid!"

### Outro Cutscene

Grick sits on the ground, dazed, rubbing his head.

**Grick:** "Ow. Ow ow ow. You're MEAN."
**Finn:** "Where's your partner? Where did he take the dragon?"
**Grick:** "Vex? Vex left hours ago. Took the little pink one up north. Said something about a... a river? A boat? I dunno. He doesn't tell me things."
**Finn:** "There were TWO of you?"
**Grick:** "Obviously! You think I could plan a robbery? I can barely plan LUNCH."

*(Rustling in bushes. Barnaby emerges.)*

---

## Boss 2: Crystal Golem — "Guardian of the Deep"

**Chapter:** 5 — Glimmer Caverns  
**Scene:** `glimmer_golem_arena`  
**Scene Type:** Platformer  
**Played As:** Barnaby  
**Role:** First major Barnaby boss. Tests fire breath, charge dash, and wall-cling. Establishes that Barnaby can hold his own.

### Visual Description

A massive underground cavern with crystal pillars rising from the floor and jutting from the walls. The Crystal Golem stands in the center — a towering figure of interlocking amethyst and quartz, twice the height of the screen viewport. Its joints (shoulders, elbows, knees) are clusters of exposed crystal that glow when heated. Four crystal pillars frame the arena. Platforms at various heights allow Barnaby to reach the golem's upper body.

### Attack Patterns

**Phase 1 (100%–66% HP) — Slow and Powerful**

| Attack | Telegraph | Pattern | Window |
|--------|-----------|---------|--------|
| **Ground Slam** | Raises both arms high (1.2 seconds) | Slams fists into the ground. Shockwave travels across the ground (must jump to avoid). Crystal debris falls from above. | After slam, arms are stuck in the ground for 3 seconds. Fire breath the exposed shoulder joints. |
| **Crystal Sweep** | Pulls one arm back (1 second) | Horizontal sweep at ground level across the arena. Must jump or use high platform to avoid. | 1.5 seconds of recovery after the sweep passes. |

*Barnaby must heat the golem's shoulder joints by hitting them with fire breath while they're exposed. Each joint takes 3 fire hits to crack. Two shoulder joints in Phase 1.*

**Phase 2 (66%–33% HP) — Faster, New Attacks**

| Attack | Telegraph | Pattern | Window |
|--------|-----------|---------|--------|
| **Crystal Rain** | Eyes flash bright (0.8 seconds) | Crystal shards fall from the ceiling in a pattern (safe spots telegraphed by shadows). | Stand in safe spots, then attack during the pause after the rain. |
| **Stomp** | Lifts one foot (1 second) | Stomps the ground — localized shockwave near foot. Smaller than Ground Slam but faster. | Wall-cling above the foot, fire breath the knee joint while it's exposed. |

*Two knee joints to crack in this phase.*

**Phase 3 (33%–0% HP) — Desperate**

| Attack | Telegraph | Pattern | Window |
|--------|-----------|---------|--------|
| **Beam** | Chest runes glow (1.5 seconds) | Fires a sustained crystal beam horizontally. Rotates slowly. Must wall-cling above or drop below the beam. | After beam ends, the golem is exhausted for 3 seconds. Charge dash into its chest to deal heavy damage. |
| **Crystal Rain** + **Ground Slam** combo | Both telegraphs overlap | Rain falls while golem slams. Requires jumping to avoid shockwave and positioning in rain safe spots simultaneously. | After combo, long 4-second recovery. |

*In Phase 3, the chest core is the target. Charge dash into it when the golem is exhausted. 3 charge hits end the fight.*

### Defeat Condition

Crack all four joints (shoulders and knees, 3 fire hits each = 12 fire hits total) then land 3 charge dashes on the exposed chest core. **Effective HP: ~24 hits.**

### Story and Emotional Purpose

This is the moment Barnaby proves he is a capable fighter on his own terms. The golem is ancient and imposing — not evil, just protecting its territory. The fight is about Barnaby's bravery and resourcefulness. The golem crumbles with a low, mournful chime, and the camera lingers on its falling form. It is a victory, but not one Barnaby celebrates.

### Intro Cutscene

The ground rumbles as Finn and Barnaby try to leave the holding chamber with the freed dragons. Crystal formations on the walls begin to vibrate.

**Finn:** "What's happening?"
**Barnaby:** "Something's waking up."

The Crystal Golem assembles from the cavern walls — crystals pulling together, forming limbs, a torso, a head. Its eyes ignite with orange light.

**Barnaby:** "Finn, get the little ones out. I'll handle this."
**Finn:** "Barnaby, that thing is HUGE—"
**Barnaby:** "I know. Go. NOW."

### Outro Cutscene

The golem collapses. Crystals cascade to the ground. Barnaby is panting, scales singed.

**Barnaby:** "Finn! It's safe now! Finn?"

The cavern groans. Rocks begin to fall. Finn is shoving the baby dragons through the exit tunnel.

**Finn:** "Barnaby! Grab the dragons and go!"
**Barnaby:** "Not without you!"
**Finn:** "I'll find another way out! GO!"

A rockslide separates them. Silence. Then, faintly through the rubble:

**Finn:** "I'm okay. I promise. I'll meet you on the other side."

---

## Mini-Boss: Gale Hawk — "Terror of the Heights"

**Chapter:** 6 — Windhollow Heights  
**Scene:** `windmill_gauntlet_3`  
**Scene Type:** Platformer  
**Played As:** Finn  
**Role:** Mid-game skill check. Tests slingshot accuracy and timing against wind mechanics.

### Visual Description

The top of the final windmill. Open sky, strong wind gusts pushing left at intervals. Three platforms at different heights. The Gale Hawk is a massive bird of prey — slate-gray, wingspan filling a third of the screen — circling above.

### Attack Patterns

**Single Phase (8 HP)**

| Attack | Telegraph | Pattern | Window |
|--------|-----------|---------|--------|
| **Dive Bomb** | Rises to top of screen, pauses for 0.8 seconds | Dives diagonally toward Finn's position. If it misses, it pulls up and circles. | Slingshot during the hover pause before the dive. Or dodge the dive and shoot during the pull-up (1 second window). |
| **Wing Gust** | Flaps wings twice (visual wind lines) | Strong gust pushes Finn toward the screen edge. If Finn is on a platform edge, he'll be pushed off. | Brace against the wind by holding toward it. Shoot during the wing flap. |
| **Talon Rake** | Swoops low across the screen | Flies horizontally at platform level. Must duck (crouch) or jump over. | Brief hover after passing across — 1 second slingshot window. |

*Pattern cycle: Dive Bomb → Wing Gust → Talon Rake → Dive Bomb. Speeds up after 4 HP lost.*

### Defeat Condition

8 slingshot hits. Charged shots deal 2 damage and stagger the hawk, interrupting its next attack.

### Story and Emotional Purpose

A skill gate before Thornmire. Proves Finn has grown as a fighter since Grick. The hawk is an obstacle, not a narrative character — but its defeat opens the way forward and reinforces that Finn is capable on his own.

### Intro / Outro

**Intro:** The hawk screeches and circles overhead as Finn reaches the windmill top. No dialogue — the wind drowns out everything. The fight begins immediately.

**Outro:** The hawk, battered, screeches once more and flies away toward the mountains. Finn catches his breath, looks out over the landscape, and sees Thornmire Swamp in the distance.

---

## Boss 3: Bog Shade — "Creature of the Mire"

**Chapter:** 7 — Thornmire Swamp  
**Scene:** `thornmire_bog_shade_arena`  
**Scene Type:** Platformer  
**Played As:** Barnaby (solo)  
**Role:** Barnaby's defining solo battle. He is alone, frightened, and fights anyway. The emotional peak of his individual arc.

### Visual Description

A flooded clearing in the deepest part of the swamp. Murky brown-green water covers the lower third of the screen. Stone platforms and gnarled tree trunks rise above the water line. The Bog Shade emerges from the water — a massive, amorphous mass of dark muck, tangled roots, and swamp debris. Its "head" is a cluster of roots with two glowing red eyes. A corrupted red crystal pulses at its center, visible when the muck recedes.

### Attack Patterns

**Phase 1 (100%–50% HP) — Rising Threat**

| Attack | Telegraph | Pattern | Window |
|--------|-----------|---------|--------|
| **Muck Slam** | One tendril-arm rises high (1 second) | Slams down on a platform. The platform shakes — if Barnaby is on it, he's knocked into the water (damage). | Jump to another platform. After the slam, the tendril stays down for 2 seconds — fire breath the arm to evaporate muck and reveal the root underneath. 3 fire hits to sever. |
| **Muck Wave** | The Shade's body churns, bubbles form (1.2 seconds) | A wave of swamp muck rolls across the water line, hitting all low platforms. | Jump above the wave or cling to a tree trunk. |
| **Submerge** | Eyes close, body sinks | The Shade sinks into the water and re-emerges from a different position. | Reposition to keep line-of-sight on the crystal core. |

*Sever both tendril-arms (3 fire hits each) to expose the crystal core. 3 fire hits to the core complete Phase 1 and trigger Phase 2.*

**Phase 2 (50%–0% HP) — Desperate Creature**

| Attack | Telegraph | Pattern | Window |
|--------|-----------|---------|--------|
| **Root Grab** | Roots emerge from the water below a platform (root tips visible for 0.5 seconds) | Roots burst up and grab the platform, pulling it down. If Barnaby is on it, he's dragged under (heavy damage). | Move off the platform when roots appear. |
| **Muck Rain** | The Shade shakes violently (1 second) | Globs of muck rain from above. Random but avoidable — small shadows on platforms indicate landing spots. | Dodge between shadows. Fire breath the exposed crystal when muck recedes between attacks. |
| **Tendril Regrowth** | Tendrils begin reforming (visible muck flowing to the arm stumps) | If left alone for 8 seconds, the severed tendrils regrow and Barnaby must sever them again. | Hit the reforming stumps with fire to prevent regrowth. |

*In Phase 2, the crystal core is periodically exposed between attacks (2-second windows). 5 fire hits to the core end the fight. If tendrils regrow, they must be severed again before the core exposes itself.*

### Defeat Condition

Sever both tendrils (6 fire hits total), then hit the crystal core 3 times (Phase 1). In Phase 2, hit the crystal core 5 more times while preventing tendril regrowth. **Effective HP: ~14 fire hits.**

### Story and Emotional Purpose

This is the hardest single-character fight in the game to this point. Barnaby is alone. He just learned he's a Guardian Dragon and that he's the real target. Finn is captured. Everything is stacked against him. This fight is about Barnaby choosing to keep going — scared, alone, and determined. When the crystal shatters and the Shade collapses into the water, Barnaby stands on the last stone platform, panting, and says one line:

**Barnaby:** "I'm coming, Finn."

### Intro Cutscene

Barnaby reaches the edge of the deep swamp. The water roils. The Bog Shade rises.

**Barnaby:** "...Of course there's a monster."

He takes a breath. His heartfire glows faintly in his chest.

**Barnaby:** "Okay. Okay. I can do this. Finn would do this. So I can do this."

### Outro Cutscene

The corrupted crystal shatters with a piercing chime. The muck collapses, the roots fall limp, and the water slowly clears. Moonlight breaks through the canopy for the first time.

Barnaby stands still for a moment. He's shaking. Then he steadies himself.

**Barnaby:** "I'm coming, Finn."

He walks toward the swamp's northern edge. Through the trees, the dark silhouette of Vesper's Keep is visible against the sky.

---

## Boss 4: Vex — "The Clever One"

**Chapter:** 8 — Vesper's Keep  
**Scene:** `keep_courtyard`  
**Scene Type:** Top-Down  
**Played As:** Finn  
**Role:** The brains of the robber duo. A fight that rewards patience and observation over reflexes.

### Visual Description

The Keep's courtyard — a stone-paved open area between the menagerie building and the main keep. Crates, barrels, and decorative hedges provide cover. A large chandelier mechanism hangs from the archway above. The courtyard has multiple levels — raised walkways along the edges, a central open area, and alcoves with barrels.

### Attack Patterns

**Phase 1 (100%–50% HP) — Cat and Mouse**

| Attack | Telegraph | Pattern | Window |
|--------|-----------|---------|--------|
| **Smoke Bomb** | Hand reaches into cloak (0.5 seconds) | Throws a smoke pellet at Finn's position. Small cloud obscures vision for 2 seconds. Vex uses the cover to reposition. | Move out of the cloud. Vex always repositions to a predictable set of hiding spots — learn them. |
| **Caltrops** | Tosses a handful at the ground (brief flash) | Caltrops scatter across a ~3 tile area. Stepping on them deals 1 damage. They persist for 5 seconds. | Avoid the area. Or slingshot the caltrops to scatter them (2 hits). |
| **Dagger Toss** | Draws dagger with a glint (0.6 seconds) | Throws a dagger in a straight line. Fast but narrow. | Sidestep. The dagger sticks in whatever it hits — if it hits a barrel, the barrel breaks, sometimes revealing items. |

*Vex is evasive. He darts between cover, attacks from unpredictable angles, and retreats when Finn gets close. The key to Phase 1 is learning his patrol pattern between hiding spots and cutting him off.*

**Phase 2 (50%–0% HP) — Cornered**

| Attack | Telegraph | Pattern | Window |
|--------|-----------|---------|--------|
| **Triple Dagger** | Three glints in rapid succession | Throws three daggers in a fan pattern. Wider coverage but each dagger is slower. | Stand between the fan gaps. |
| **Trap Wire** | Crouches briefly (0.8 seconds) | Sets an invisible tripwire between two objects. If Finn walks through it, he's stunned for 1 second. Visible on close inspection (faint glint). | Watch for the glint. Or fire slingshot at the wire to disarm it. |
| **Chandelier Sequence** | Vex runs to the archway mechanism | Drops the chandelier on Finn's position. Massive but telegraphed. | Dodge. Then use slingshot to break the chandelier mechanism so Vex can't use it again. Alternatively, LURE Vex under the chandelier and trigger it yourself (slingshot the rope) for massive damage. |

### Defeat Condition

Reduce Vex's HP to 0. Vex has **10 HP**. Slingshot hits deal 1 damage. Charged shots deal 2. Dropping the chandelier on Vex deals 4. The chandelier trick is optional but heavily rewarded.

### Story and Emotional Purpose

Vex is everything Grick isn't: smart, prepared, and dangerous. This fight proves that Finn has grown from a kid who stumbled through a cave into someone who can outthink a professional thief. It's also satisfying payback — Vex has been one step ahead the entire game. Now Finn catches him.

### Intro Cutscene

Finn enters the courtyard. Vex leans against the archway, arms crossed.

**Vex:** "You again. I have to admit, I'm almost impressed."
**Finn:** "It's over, Vex. I freed the dragons in the caverns. I know about Vesper. I know about everything."
**Vex:** "You know nothing, kid. You think this is about a few dragons? Vesper is building something bigger than you can imagine."
**Finn:** "Then she can explain it to the police."
**Vex:** "The police? Oh, that's adorable." *(Draws a dagger)* "Fine. Let's finish this."

### Outro Cutscene

Vex stumbles, his hood fallen back, revealing a thin, angular face with a scar across his nose. He's clutching his side.

**Vex:** "You — you CHEATED—"
**Finn:** "I used the room. That's not cheating, that's paying attention."
**Vex:** "It doesn't matter. Vesper already knows the Guardian is coming. She's ready for him."
**Finn:** "Yeah. And he's ready for her."

---

## Boss 5: Grick & Vex Rematch — "The Duo"

**Chapter:** 8 — Vesper's Keep  
**Scene:** `keep_courtyard` (continues from Vex fight)  
**Scene Type:** Top-Down  
**Played As:** Finn  
**Role:** Combined duo fight. Tests everything Finn has learned. The robbers' last stand.

### Visual Description

Same courtyard, but now Grick crashes through a side door to back up Vex. Both are in the arena simultaneously. The chandelier is already down (or not, depending on whether the player used it against Vex).

### Attack Patterns

**Single Phase (combined fight)**

Grick and Vex attack simultaneously with coordinated patterns:

| Attack | Performer | Pattern | Counter |
|--------|-----------|---------|---------|
| **Bull Charge** | Grick | Charges at Finn in a line (same as Chapter 3 but faster). | Lure Grick into Vex's caltrops or trap wires. He takes damage from them. |
| **Dagger Barrage** | Vex | Throws daggers from cover while Grick charges. | Use Grick's body as a shield — he blocks the daggers without taking damage. |
| **Pincer Move** | Both | Grick charges from one side, Vex dashes from the other. Simultaneous. | Dash between them at the last moment — they collide with each other (both stunned for 2 seconds). |
| **Smoke Retreat** | Vex | When Grick is stunned, Vex throws smoke and tries to revive him. | Hit Vex during the revive animation to interrupt it. Grick stays stunned longer if the revive fails. |

### Defeat Condition

Reduce both to 0 HP. Grick has **6 HP** (weakened from the earlier fight in the story). Vex has **6 HP** (weakened from the previous fight). The key mechanic is using them against each other — Grick's charges can hit Vex if positioned correctly (2 damage to Vex), and Vex's traps can snare Grick (1 damage + stun).

### Story and Emotional Purpose

This is the comedic catharsis fight. The player has been chasing these two since Chapter 1. Watching them get in each other's way, trigger each other's traps, and stumble over each other is deeply satisfying. The tone is lighter than the fights before and after — a breath of levity before the final boss.

### Intro Cutscene

Grick bursts through the door.

**Grick:** "VEX! I heard fighting! Are you — oh. It's the KID again?"
**Vex:** "YES, it's the kid again! Help me, you oaf!"
**Grick:** "I dunno, Vex, he beat me up pretty bad last time..."
**Vex:** "TOGETHER, Grick! We do it TOGETHER!"
**Grick:** "...Okay. But if he hits me in the face, I'm leaving."

### Outro Cutscene

Both are on the ground, groaning.

**Grick:** "I told you... I told you this job was bad luck..."
**Vex:** "Shut up, Grick."
**Grick:** "The dragon lady is gonna be SO mad at us."
**Vex:** "I said SHUT UP."

Finn steps over them and heads into the main keep.

---

## Final Boss: Madame Vesper — "The Collector"

**Chapter:** 8 — Vesper's Keep  
**Scene:** `keep_extractor_room`  
**Scene Type:** Platformer  
**Played As:** Finn (Phase 1) → Barnaby (Phase 2) → Both, switching (Phase 3)  
**Role:** The climax. Everything the game has taught the player about both characters is tested.

### Visual Description

The Extractor Room is the largest arena in the game — a cavernous hall dominated by the **Heartfire Extractor**, a massive crystal-and-metal machine that reaches from floor to ceiling. Four power conduits connect to the machine at the corners of the room. Platforms at multiple heights surround the Extractor. The room glows with sickly violet light from the machine. Vesper stands on the central platform in front of the Extractor's core.

### Phase 1 — Finn vs. The Machine (100%–66%)

Vesper activates the Extractor. Barnaby is caught in the machine's drain field — pinned to the ground, heartfire visibly being pulled from his chest. Finn must destroy the four conduits to weaken the machine and free Barnaby.

| Attack | Source | Pattern | Counter |
|--------|--------|---------|---------|
| **Heartfire Beam** | Extractor | A beam sweeps across the arena in a slow arc. Deals 2 damage. | Jump over or duck under (platform height dependent). |
| **Crystal Shards** | Vesper (gestured command) | Vesper gestures and crystal shards launch from the walls at Finn's position. 3-burst pattern. | Move between bursts. The shards telegraph with a brief glow on the wall before launching. |
| **Conduit Pulse** | Conduits | Each conduit periodically pulses energy outward in a ring. | Jump over the pulse ring. Slingshot the conduit (3 hits each) to destroy it. |

*Destroy all 4 conduits (12 slingshot hits total). Each destroyed conduit causes a partial power failure — the beam sweeps slower, Vesper's shard attacks have longer gaps. When all 4 are down, Barnaby breaks free.*

### Phase 2 — Barnaby vs. The Core (66%–33%)

Barnaby is free but weakened. The Extractor's core is exposed. Barnaby must reach it and destroy it while Vesper tries to stop him.

| Attack | Source | Pattern | Counter |
|--------|--------|---------|---------|
| **Energy Bolts** | Vesper | Fires bolts of stored heartfire at Barnaby. Fast, straight-line. 2 damage each. | Fire breath to deflect them. Timing: fire when the bolt is 2 tiles away. |
| **Crystal Barrier** | Vesper | Erects a crystal wall between Barnaby and the core. Blocks path. | Charge dash through it (1 hit to break). Or fire breath to melt it (3 hits). |
| **Teleport Strike** | Vesper | Disappears into particles, reappears next to Barnaby with a melee strike. | Watch for particle swirl (0.7 seconds before she reappears). Dash away from the particles. |

*Barnaby must reach the Extractor core and fire-breath it. The core takes 5 fire hits. Vesper's attacks try to prevent Barnaby from getting close. When the core is destroyed, the Extractor explodes in a flash of light.*

### Phase 3 — Both vs. Crystal Vesper (33%–0%)

Vesper, desperate, absorbs all remaining stolen heartfire into herself and transforms into **Crystal Vesper** — encased in jagged crystal armor, floating above the ground, crystal wings spread. She is powerful but unstable.

| Attack | Source | Pattern | Counter |
|--------|--------|---------|---------|
| **Energy Arc** | Crystal Vesper | Sweeping beam in a wide horizontal arc. 2 damage. | Jump over (Barnaby can glide above it). Finn ducks behind a platform. |
| **Crystal Rain** | Crystal Vesper | Summons crystal shards from above. Shadows indicate landing spots. | Move between shadows. Slingshot her during the casting animation (she's stationary for 1.5 seconds). |
| **Shockwave Slam** | Crystal Vesper | Descends rapidly and slams the ground. Radial shockwave. | Wall-cling or double-jump. After the slam, she's grounded for 2 seconds — Barnaby charges, Finn shoots. |
| **Desperate Plea** | Crystal Vesper | Stops attacking, floats in place, screams. Brief invulnerability. | No attack — narrative moment. Lasts 2 seconds. Player waits. She resumes with a faster pattern afterward. |

**Switching mechanic:** The game prompts character switches at key moments:
- After Crystal Rain → Switch to Finn (slingshot her exposed crystal armor while she casts)
- After Shockwave Slam → Switch to Barnaby (charge dash into her grounded form)
- Finn's slingshot shatters crystal armor plates (4 plates total, 2 hits each = 8 slingshot hits)
- Barnaby's charge dash deals heavy damage to exposed flesh under shattered armor (3 charge hits to end the fight)

The switches are prompted by a brief flash + the companion character calling out: **Finn:** "Barnaby, now!" / **Barnaby:** "Finn, hit the crystals!"

### Defeat Condition

**Phase 1:** 12 slingshot hits on conduits. **Phase 2:** 5 fire hits on Extractor core. **Phase 3:** 8 slingshot hits (armor) + 3 charge dashes (final blows). **Total engagement: ~28 hits across all three phases.**

### Story and Emotional Purpose

This fight is the emotional climax of the entire game. Phase 1 is about Finn fighting to save Barnaby. Phase 2 is about Barnaby fighting despite being weakened. Phase 3 is about them fighting together — each doing what the other cannot. The switching mechanic is not a gimmick but the mechanical expression of the game's thesis: you are stronger together.

Vesper's "desperate plea" attack — where she stops fighting and screams — is a deliberate choice. For two seconds, the villain is not a threat. She's a frightened person. The game does not let the player attack her during this moment. It forces them to wait, to see her as human.

### Intro Cutscene

Finn and Barnaby enter the grand hall. Vesper stands before the Extractor, composed, hands behind her back.

**Vesper:** "Ah. The children. I was wondering when you'd arrive."
**Finn:** "It's over, Vesper. Your robbers are done. Your cages are open."
**Vesper:** "Over? No, dear boy. It's just beginning."

She turns to Barnaby.

**Vesper:** "Guardian. I've waited twenty years for you. Do you know what you carry inside that little green chest of yours?"
**Barnaby:** "My heartfire."
**Vesper:** "Your heartfire. The most powerful force in the Hearthland. With it, I could stop time itself. No more aging. No more fading. No more forgetting."
**Finn:** "You can't have it."
**Vesper:** "I'm not asking him." *(To Barnaby)* "Give it willingly. One flame for the freedom of every dragon in this room. That's fair, isn't it?"

Long pause. Barnaby looks at the caged dragons. Looks at Finn. Looks at Vesper.

**Barnaby:** "My fire isn't for trade. It's mine. And these dragons aren't yours to bargain with."

Vesper's composure cracks.

**Vesper:** "Then I'll TAKE it."

She activates the Extractor. The machine roars to life.

### Outro Cutscene

The Extractor shatters. Stolen heartfire flows outward in streams of light, returning to the caged dragons, who glow with warmth. Cages pop open. Baby dragons stumble out, blinking in the light.

Vesper collapses. Without the heartfire sustaining her, she ages — her hair thins, her skin wrinkles, her hands tremble. She looks at them and whispers.

**Vesper:** "I wasted it. All of it. Twenty years... chasing fire... and I let my own go out."

Barnaby walks up to her. She flinches.

Barnaby breathes a small, gentle puff of warm fire over her hands. Not an attack. Just warmth.

**Barnaby:** "Heartfire isn't something you take. It's something you share."

Vesper looks at him. For the first time, she has no answer. She simply closes her eyes.

Pip runs to Barnaby and nuzzles against him. Finn puts his hand on Barnaby's head. The camera pulls back as sunlight finally breaks through the shattered crystal windows of the hall.
