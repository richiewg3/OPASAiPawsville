# 03 — Characters

All sprite sizes reference the GBC tile grid (8×8 pixels per tile). "16×16" means a 2×2 tile sprite. "16×24" means a 2×3 tile sprite. Palette color 0 is always transparent for sprites.

---

## PLAYABLE CHARACTERS

---

### Finn — The Protagonist

**Role:** Primary playable character. Human boy, explorer, heart of the adventure.

**Physical Description:**
Finn is a 12-year-old boy with wild, unkempt brown hair that sticks out in every direction. He wears a red bandana tied around his forehead (his father's), a bright yellow short-sleeved shirt, brown knee-length shorts, and scuffed leather boots. He carries a worn leather satchel at his hip (his father's explorer bag). His eyes are large and dark brown. He has a slightly upturned nose and a gap between his front teeth. He is on the small side for his age — scrappy rather than strong.

**Personality:**
Curious, resourceful, kind, impulsive. Finn leads with questions: "What's over there?" and "What happens if I...?" He fixes things, builds things, and figures things out on the fly. He is deeply loyal to the people he loves but carries a quiet fear of loss that he doesn't talk about. He covers his anxieties with enthusiasm and forward motion — if he keeps moving, he doesn't have to sit with the worry.

**Backstory:**
Raised in Pawsville by his mother Laurel. His father Rowan, an explorer and cartographer, vanished three years ago on a northern expedition. Finn found Barnaby as a shivering hatchling two years ago and they've been inseparable since. Finn maps Pawsville obsessively, a habit inherited from his father.

**Dialogue Samples:**
1. "Barnaby? Barnaby! ...He's not here. He's never not here."
2. "I don't care if the police say it's too dangerous. My best friend is out there."
3. "Look — tracks! And one of Barnaby's scales. He went this way. Come on!"
4. "Mrs. Willowby, I promise. I'll bring Pip home. And Barnaby too."
5. "Dad used to say the best maps are the ones you draw yourself. I think he meant more than maps."

**Animation States:**
| State | Description |
|-------|-------------|
| idle_down | Standing, facing down, slight breathing motion |
| idle_up | Standing, facing up |
| idle_left | Standing, facing left |
| idle_right | Standing, facing right |
| walk_down | 4-frame walk cycle, facing down |
| walk_up | 4-frame walk cycle, facing up |
| walk_left | 4-frame walk cycle, facing left |
| walk_right | 4-frame walk cycle, facing right |
| slingshot_aim | Arm raised, slingshot drawn back (directional variants) |
| slingshot_fire | Arm snaps forward, pellet released |
| throw | Overhand throw animation |
| hurt | Knocked back, flinch frame |
| fall | Arms flailing, falling downward (platformer) |
| jump | Legs tucked, rising (platformer) |
| land | Crouch on landing (platformer) |
| wall_slide | Pressed against wall, sliding down (platformer) |
| climb_ladder | 2-frame climbing loop |
| push | Pushing against a heavy object |
| interact | Reaching forward (opening chest, reading sign) |
| sleep | Curled up, Z's above head (opening scene) |
| celebrate | Fist pump, small jump |

**Sprite Size:** 16×16 (top-down), 16×16 (platformer)

**GBC Sprite Palette:**
| Slot | Role | Hex | Color |
|------|------|-----|-------|
| 0 | Transparent | — | — |
| 1 | Skin / light accent | `#F8D8A8` | Warm peach |
| 2 | Yellow shirt / bandana highlight | `#F8C838` | Bright gold-yellow |
| 3 | Hair / boots / outlines | `#583820` | Dark brown |

**Pixel Art Generation Prompt:**
"16×16 pixel sprite of a young boy with messy brown hair, red bandana on forehead, bright yellow short-sleeved shirt, brown shorts, brown boots, leather satchel at hip. Expressive, round face with large dark eyes. GBC 4-color palette: peach skin, gold-yellow clothing, dark brown hair and outlines. Top-down RPG perspective, facing downward. Clean pixel art, no anti-aliasing."

---

### Barnaby — The Dragon

**Role:** Second playable character. Anthropomorphic baby green dragon. Finn's best friend.

**Physical Description:**
Barnaby is a small, bipedal green dragon who stands roughly two-thirds of Finn's height. He has smooth, bright green scales, a pale yellow-green belly, and large, expressive amber eyes. His head is round with two small nubs where horns will eventually grow. He has small wings on his back — too small for true flight but large enough for gliding. His tail is about as long as he is tall, thick at the base and tapering to a soft point. He has stubby arms with three-fingered claws and digitigrade legs with clawed feet. When he smiles, you can see small, blunt teeth. A faint green glow emanates from his chest when his heartfire is strong.

**Personality:**
Brave, loyal, sweet, earnest, stubborn. Barnaby says what he means and means what he says. He doesn't understand sarcasm, he takes promises seriously, and he never, ever gives up on someone he cares about. He loves berries (especially blueberries), warm rocks, rainy afternoons, and Finn. He is afraid of the dark (ironic for a fire-breathing dragon), and he snores. He has a tendency to bite off more than he can chew because he doesn't want anyone else to get hurt.

**Backstory:**
Found as a hatchling under an abandoned porch in Pawsville with no nest, no parent, no hearthstone. Raised by Finn. Unaware of his origins. Secretly a Guardian Dragon — the first in a century — with an extraordinarily powerful heartfire. The main villain, Vesper, is ultimately after him.

**Dialogue Samples:**
1. "Pip was crying, Finn. I could hear her through the wall. I had to go."
2. "I'm not scared. ...Okay, I'm a little scared. But I'm going anyway."
3. "Finn, look! I found a berry bush! ...Wait, those might be poisonous. Finn? Finn, are those poisonous?"
4. "I don't care what I am. Guardian, regular, whatever. I'm Barnaby. I'm YOUR dragon. That's enough."
5. "Heartfire isn't something you take. It's something you share."

**Animation States:**
| State | Description |
|-------|-------------|
| idle_down | Standing, facing down, tail swaying gently |
| idle_up | Standing, facing up |
| idle_left | Standing, facing left |
| idle_right | Standing, facing right |
| walk_down | 4-frame waddle-walk, facing down |
| walk_up | 4-frame waddle-walk, facing up |
| walk_left | 4-frame waddle-walk, facing left |
| walk_right | 4-frame waddle-walk, facing right |
| fire_breath | Mouth open, puff of fire (directional variants) |
| tail_whip | Tail swings in an arc |
| charge | Head down, lunging forward |
| glide | Wings spread, horizontal drift (platformer) |
| wall_cling | Claws dug into wall surface (platformer) |
| wall_climb | 2-frame climbing loop on vertical surface |
| swim | Paddle animation, head above water |
| hurt | Knocked back, eyes squeezed shut |
| jump | Legs tucked, wings half-spread (platformer) |
| land | Crouched landing |
| climb_ladder | 2-frame climbing loop |
| sleep | Curled in a ball, tail over nose, gentle breathing |
| happy | Bouncing in place, small fire puff |
| scared | Hunched, eyes wide, tail wrapped around body |
| heartfire_glow | Chest glows bright green (cutscene only) |

**Sprite Size:** 16×16 (top-down), 16×16 (platformer)

**GBC Sprite Palette:**
| Slot | Role | Hex | Color |
|------|------|-----|-------|
| 0 | Transparent | — | — |
| 1 | Belly / light highlights | `#D0E868` | Pale yellow-green |
| 2 | Main scales | `#40A828` | Bright green |
| 3 | Eyes / outlines / claws | `#183810` | Dark forest green |

**Pixel Art Generation Prompt:**
"16×16 pixel sprite of a small, cute bipedal baby dragon. Bright green scales, pale yellow-green belly, large amber eyes, small horn nubs on head, small wings on back, thick tail. Round, friendly proportions. GBC 4-color palette: pale yellow-green belly, bright green scales, dark green outlines. Top-down RPG perspective, facing downward. Clean pixel art, no anti-aliasing."

---

## KEY NPCs AND ALLIES

---

### Laurel — Finn's Mother

**Role:** Supporting NPC. Emotional anchor. Appears in Chapters 1 and 8 (ending).

**Physical Description:**
A woman in her mid-30s with long brown hair pulled back in a practical braid. She wears a simple green dress with a white apron (she runs the general store). Warm, tired eyes. She looks like Finn, or rather, Finn looks like her.

**Personality:**
Warm, practical, quietly strong. Laurel worries about Finn constantly but knows she can't keep him from being who he is — an explorer, like his father. She channels her anxiety into work. She is the kind of parent who packs your bag with extra supplies and then pretends she didn't.

**Backstory:**
Married Rowan young. Ran the store while he explored. When he vanished, she held the family together through sheer will. She hasn't given up hope but has learned to live without answers.

**Dialogue Samples:**
1. "Finn, your breakfast is — Finn? ...That boy is already out the door."
2. "Be careful. Please. I know you won't listen, but — be careful."
3. "Your father's compass is on the nightstand. He'd want you to have it."
4. "You came home. You came home. Don't you ever — I'm so glad you came home."

**Animation States:**
| State | Description |
|-------|-------------|
| idle_down | Standing behind store counter |
| walk_down / walk_up / walk_left / walk_right | 2-frame walk cycle |
| worried | Hands clasped, slight lean forward |
| hug | Arms extended (cutscene) |

**Sprite Size:** 16×16

**GBC Sprite Palette:**
| Slot | Role | Hex | Color |
|------|------|-----|-------|
| 0 | Transparent | — | — |
| 1 | Skin / apron | `#F8D8A8` | Warm peach |
| 2 | Dress | `#48A848` | Soft green |
| 3 | Hair / outlines | `#483818` | Dark brown |

**Pixel Art Generation Prompt:**
"16×16 pixel sprite of a kind-looking woman with long brown hair in a braid, wearing a green dress with white apron. Warm expression, practical appearance. GBC 4-color palette. Top-down RPG perspective, facing downward. Clean pixel art."

---

### Mrs. Willowby — The Neighbor

**Role:** Supporting NPC. Catalyst for the adventure. Appears in Chapters 1 and 8 (ending).

**Physical Description:**
An elderly woman, small and round, with white hair in a bun and tiny round spectacles. She wears a lavender shawl over a cream-colored dress. She walks with a slight stoop and always has a handkerchief in hand.

**Personality:**
Gentle, grandmotherly, deeply attached to her dragons. She raised Pip from an egg and treats her like a grandchild. The robbery devastates her — not because of property but because Pip is family. She has more steel in her than people expect; she traveled all the way to Vesper's Keep for the ending despite her age.

**Backstory:**
Retired schoolteacher. Widowed. Found purpose in raising baby dragons after her husband passed. Pip is her third dragon — the other two grew up and moved to the wild, as dragons do.

**Dialogue Samples:**
1. "They took her, Finn. They took my Pip. She must be so frightened..."
2. "Barnaby ran after them. Brave little thing. Just bolted into the dark."
3. "I'm old, dear, but I'm not useless. I walked here, didn't I? Now where is my Pip?"

**Animation States:**
| State | Description |
|-------|-------------|
| idle_down | Standing, slightly stooped, hankie in hand |
| walk_down / walk_left / walk_right | 2-frame slow walk |
| crying | Dabbing eyes with handkerchief |
| hug_pip | Arms around small dragon (cutscene) |

**Sprite Size:** 16×16

**GBC Sprite Palette:**
| Slot | Role | Hex | Color |
|------|------|-----|-------|
| 0 | Transparent | — | — |
| 1 | Skin / dress | `#F8E8D0` | Pale cream |
| 2 | Shawl | `#B898D8` | Soft lavender |
| 3 | Hair / outlines / spectacles | `#585868` | Gray |

**Pixel Art Generation Prompt:**
"16×16 pixel sprite of a small, round elderly woman with white hair in a bun, tiny round spectacles, lavender shawl over cream dress. Gentle, grandmotherly. GBC 4-color palette. Top-down RPG, facing downward. Clean pixel art."

---

### Pip — Mrs. Willowby's Dragon

**Role:** Key NPC. The stolen dragon. Motivation for the first half of the story. Non-combatant.

**Physical Description:**
A baby dragon roughly the size of a house cat. Soft pink scales with a cream-white belly. Large, dewy blue eyes. Tiny translucent wings. Short tail with a rounded tip. Smaller and more delicate than Barnaby.

**Personality:**
Timid, sweet, gentle. Pip is the quietest dragon you'll ever meet. She hides behind Barnaby when she's scared (which is often). She communicates mostly through chirps and soft coos. Despite her timidity, she shows flashes of courage — she bit Grick's hand during the robbery, which is how Barnaby was able to track them by Grick's yelps.

**Dialogue Samples:**
1. *(chirps and nuzzles Barnaby)*
2. "B-Barnaby? You came? You really came?"
3. "I tried to be brave. I bit the big one. On the thumb."

**Animation States:**
| State | Description |
|-------|-------------|
| idle_down | Sitting, tail curled around body |
| walk_down / walk_left / walk_right | 2-frame toddling walk |
| scared | Cowering, wings over eyes |
| nuzzle | Leaning against another character |
| chirp | Mouth open, musical note above head |

**Sprite Size:** 8×8 (very small, single tile)

**GBC Sprite Palette:**
| Slot | Role | Hex | Color |
|------|------|-----|-------|
| 0 | Transparent | — | — |
| 1 | Belly / highlights | `#F8E8F0` | Pale pink-white |
| 2 | Main scales | `#F080A0` | Soft pink |
| 3 | Eyes / outlines | `#802848` | Deep rose |

**Pixel Art Generation Prompt:**
"8×8 pixel sprite of a tiny, cute baby dragon. Soft pink scales, cream-white belly, large blue eyes, tiny translucent wings. Very small, cat-sized proportions. GBC 4-color palette: pale pink-white, soft pink, deep rose. Top-down RPG, facing downward. Clean pixel art."

---

### Milo — Museum Curator

**Role:** Supporting NPC. Provides the Gilded Menagerie clue. Tutorial guide for investigation mechanics.

**Physical Description:**
A young man (early 20s) with messy red hair, large round glasses, and a green vest over a white shirt. Always has ink stains on his fingers. Animated and expressive — talks with his hands.

**Personality:**
Enthusiastic, nerdy, excitable. Milo became Pawsville's museum curator because nobody else wanted the job and he was the only person who applied. He treats every artifact like a treasure and every visitor like a fellow scholar. He knows an astonishing amount about dragon history and almost nothing about anything practical.

**Backstory:**
Grew up in a bigger city, came to Pawsville for "fieldwork," and never left. The museum is small (three rooms) but Milo maintains it with genuine passion.

**Dialogue Samples:**
1. "A golden bird in a cage! I KNOW that insignia! Hold on — where did I put that newspaper..."
2. "The Gilded Menagerie! A traveling curiosity show. They were in the papers last year. Something about exotic creature exhibitions..."
3. "Finn, this is HUGE. If the Menagerie is involved, this isn't a simple robbery. This is organized."
4. "Wait, you're going after them? Alone? That's — that's incredibly brave and ALSO incredibly unwise!"

**Animation States:**
| State | Description |
|-------|-------------|
| idle_down | Standing, adjusting glasses |
| walk_down / walk_left / walk_right | 2-frame hurried walk |
| excited | Bouncing, arms gesturing |
| reading | Holding newspaper / book |

**Sprite Size:** 16×16

**GBC Sprite Palette:**
| Slot | Role | Hex | Color |
|------|------|-----|-------|
| 0 | Transparent | — | — |
| 1 | Skin / shirt | `#F8D8B0` | Warm peach |
| 2 | Vest / glasses frames | `#38A850` | Green |
| 3 | Hair / outlines | `#A03010` | Red-brown |

**Pixel Art Generation Prompt:**
"16×16 pixel sprite of a young man with messy red hair, large round glasses, green vest over white shirt. Expressive, nerdy appearance. GBC 4-color palette. Top-down RPG, facing downward. Clean pixel art."

---

### Chief Bramble — Police Chief

**Role:** Minor NPC. Blocks the forest path. Represents well-meaning but ineffective authority.

**Physical Description:**
A heavyset, middle-aged man with a bushy mustache and a blue uniform cap that's slightly too small for his head. Square jaw, kind eyes, permanent look of mild concern.

**Personality:**
Well-meaning, by-the-book, overwhelmed. Bramble genuinely cares about Pawsville's safety but has never dealt with anything worse than a fence dispute. The robbery has him rattled. He sets up a blockade not because he doesn't care but because he doesn't know what else to do.

**Dialogue Samples:**
1. "Now, Finn, I know you're worried about Barnaby, but that forest isn't safe. We've got it handled."
2. "Handled? Well — we've got barricades up. That's handling it. Partially."
3. "You went in ANYWAY? I — I should be angry. But you brought them home. I... good job, kid."

**Animation States:**
| State | Description |
|-------|-------------|
| idle_down | Standing with arms crossed |
| walk_down / walk_left / walk_right | 2-frame official walk |
| worried | Pushing cap back, scratching head |

**Sprite Size:** 16×16

**GBC Sprite Palette:**
| Slot | Role | Hex | Color |
|------|------|-----|-------|
| 0 | Transparent | — | — |
| 1 | Skin / shirt | `#F8D0A8` | Warm peach |
| 2 | Uniform | `#3858A8` | Blue |
| 3 | Mustache / hat brim / outlines | `#282838` | Near-black |

**Pixel Art Generation Prompt:**
"16×16 pixel sprite of a heavyset middle-aged police chief with a bushy mustache, blue uniform, and slightly too-small cap. Friendly but serious. GBC 4-color palette. Top-down RPG, facing downward. Clean pixel art."

---

### Captain Reedway — Ferry Captain

**Role:** Supporting NPC. Riverbend Village. Provides transportation and the lantern key item.

**Physical Description:**
A tall, broad-shouldered man in his 50s with a weathered face, gray-streaked black hair pulled into a short ponytail, and a heavy canvas coat. He has a gold earring in his left ear and rope-calloused hands. Perpetual squint from years on the water.

**Personality:**
Gruff, taciturn, secretly kind. Reedway communicates in short sentences and meaningful grunts. He's seen a lot and doesn't impress easily — but Finn and Barnaby's determination earns his respect. He lost a dragon companion of his own years ago to poachers, which is why he quietly helps without being asked twice.

**Dialogue Samples:**
1. "Ferry's broke. Ropes cut. Someone didn't want folks following them upriver."
2. "Your dragon wants to swim the rapids? Hm. He's got guts. Or no sense. Same thing, sometimes."
3. "Here. Lantern. Caverns are dark. Don't lose it."
4. "I had a dragon once. River serpent got her. If your little green friend can save those others... well. Good."

**Animation States:**
| State | Description |
|-------|-------------|
| idle_down | Standing, arms folded, squinting |
| walk_down / walk_left / walk_right | 2-frame heavy walk |
| give_item | Extending hand with item |
| steering | At the ferry wheel (cutscene) |

**Sprite Size:** 16×16

**GBC Sprite Palette:**
| Slot | Role | Hex | Color |
|------|------|-----|-------|
| 0 | Transparent | — | — |
| 1 | Skin / shirt | `#D8B888` | Tanned peach |
| 2 | Coat | `#687048` | Olive canvas |
| 3 | Hair / outlines | `#282828` | Near-black |

**Pixel Art Generation Prompt:**
"16×16 pixel sprite of a tall, weathered ferry captain with gray-streaked black hair in a ponytail, heavy canvas coat, gold earring. Gruff, experienced appearance. GBC 4-color palette. Top-down RPG, facing downward. Clean pixel art."

---

### Ember — Dragon Keeper

**Role:** Supporting NPC. Windhollow Sanctuary. Provides story information and the path to Vesper's Keep.

**Physical Description:**
A teenage girl (16–17) with short, spiky dark hair, a red scarf, and a leather jacket with burn marks on the sleeves. She has sharp features, determined eyes, and a small scar on her chin from a dragon-related mishap. She moves with restless energy.

**Personality:**
Fierce, passionate, protective. Ember runs the Windhollow Dragon Sanctuary practically single-handedly (the previous keeper retired). She is furious about the Gilded Menagerie and has been trying to get the authorities to act for months. She respects Barnaby immediately — not because he's a Guardian, but because he fought for Pip.

**Backstory:**
Grew up at the sanctuary. Her parents were dragon keepers before her. She has dedicated her life to protecting dragons and takes every loss personally.

**Dialogue Samples:**
1. "You freed the dragons in the caverns? Both of you? You're either heroes or lunatics. Maybe both."
2. "I've been screaming about the Menagerie for months. Nobody listens. Vesper's got too many friends in high places."
3. "Her keep is past Thornmire Swamp. It's dangerous, it's guarded, and nobody's come back from it. Still going? ...Good. I was hoping you'd say that."
4. "Barnaby. Whatever happens in there — you bring those dragons home. All of them."

**Animation States:**
| State | Description |
|-------|-------------|
| idle_down | Standing, arms at sides, scarf blowing |
| walk_down / walk_left / walk_right | 2-frame brisk walk |
| pointing | Arm extended, pointing toward something |
| angry | Fists clenched, leaning forward |

**Sprite Size:** 16×16

**GBC Sprite Palette:**
| Slot | Role | Hex | Color |
|------|------|-----|-------|
| 0 | Transparent | — | — |
| 1 | Skin / scarf | `#F8C0A0` | Warm peach |
| 2 | Jacket | `#A04030` | Worn red-brown |
| 3 | Hair / outlines | `#181828` | Near-black |

**Pixel Art Generation Prompt:**
"16×16 pixel sprite of a teenage girl with short spiky dark hair, red scarf, leather jacket with burn marks. Sharp, determined expression. GBC 4-color palette. Top-down RPG, facing downward. Clean pixel art."

---

### Old Sorrel — The Hermit

**Role:** Supporting NPC. Thornmire Swamp. Reveals Barnaby's Guardian Dragon identity.

**Physical Description:**
An ancient, hunched woman wrapped in layers of mossy brown and green robes. Her hair is long, white, and tangled with dried reeds. Her face is deeply lined but her eyes are piercingly bright — pale blue, almost luminous. She carries a gnarled walking stick and is always accompanied by a small, elderly toad that sits on her shoulder.

**Personality:**
Eccentric, cryptic, sharp. Sorrel speaks in half-riddles and full truths. She is grumpy about visitors but softens immediately around dragons. She knows more about dragon lore than any living person because she has spent sixty years living among them in the swamp. She is the closest thing the Hearthland has to a dragon sage.

**Dialogue Samples:**
1. "A visitor. In MY swamp. The manners on young people these days — walking in without even a gift of fish."
2. "Guardian fire. Haven't seen that glow in a hundred years. No wonder she's after you."
3. "Vesper thinks heartfire is fuel. Like lamp oil. Fool woman. Heartfire is a soul, little dragon. YOUR soul."
4. "You want to march into her Keep? Alone? Hm. You remind me of someone. ...Me. I was also very stupid when I was young."

**Animation States:**
| State | Description |
|-------|-------------|
| idle_down | Standing hunched, leaning on stick, toad on shoulder |
| walk_down / walk_left / walk_right | 2-frame shuffling walk |
| pointing_stick | Jabbing walking stick at something |
| recognizing | Leaning forward, eyes wide (cutscene) |

**Sprite Size:** 16×16

**GBC Sprite Palette:**
| Slot | Role | Hex | Color |
|------|------|-----|-------|
| 0 | Transparent | — | — |
| 1 | Skin / eyes | `#D8D0C0` | Pale parchment |
| 2 | Robes | `#687830` | Mossy green-brown |
| 3 | Stick / outlines / shadows | `#303018` | Dark moss |

**Pixel Art Generation Prompt:**
"16×16 pixel sprite of a hunched ancient woman in mossy brown-green robes, long tangled white hair, gnarled walking stick, small toad on shoulder. Eccentric swamp hermit appearance. GBC 4-color palette. Top-down RPG, facing downward. Clean pixel art."

---

## VILLAINS

---

### Grick — The Big Robber

**Role:** Recurring antagonist. Boss (Chapter 3), rematch boss (Chapter 8). Comic relief with genuine threat.

**Physical Description:**
Massive, barrel-shaped man with a bald head, a single gold tooth, and arms like tree trunks. Wears a dark gray sleeveless tunic, heavy boots, and leather gloves. A black cloth mask hangs around his neck (he keeps forgetting to put it on). He has a prominent underbite and beady eyes.

**Personality:**
Dim, strong, strangely endearing. Grick follows orders because Vex tells him to and because Vesper pays well. He doesn't enjoy hurting things — he just doesn't think about whether what he's doing is wrong. He talks to himself constantly, argues with himself about directions, and gets genuinely confused when things don't go as planned. He is the physical threat of the duo while Vex is the brains.

**Backstory:**
Former dockworker who fell in with Vex after losing his job. He doesn't fully understand what the Gilded Menagerie does with the dragons and doesn't ask.

**Dialogue Samples:**
1. "Okay, Grick, think. Vex said go north. Which way is north? ...All the trees look the same, Grick."
2. "Hey! Kid! You shouldn't be here! This is — uh — official robber business! Go away!"
3. "I didn't WANT to grab the little pink one! She BIT me! On the THUMB!"
4. "Vex is gonna be SO mad at me. Vex is always mad at me."

**Animation States:**
| State | Description |
|-------|-------------|
| idle_down | Standing, scratching head |
| walk_down / walk_left / walk_right | 2-frame heavy stomp walk |
| charge | Head down, running forward |
| punch | Wide haymaker swing |
| stunned | Stars circling head, wobbling |
| defeated | Sitting on ground, dazed |
| argue_self | Gesturing at nobody |

**Sprite Size:** 16×24 (taller than standard NPCs — emphasizes his size)

**GBC Sprite Palette:**
| Slot | Role | Hex | Color |
|------|------|-----|-------|
| 0 | Transparent | — | — |
| 1 | Skin | `#E0B888` | Tanned |
| 2 | Tunic / gloves | `#606068` | Dark gray |
| 3 | Boots / outlines | `#282028` | Near-black |

**Pixel Art Generation Prompt:**
"16×24 pixel sprite of a huge, barrel-shaped bald man with a gold tooth, dark gray sleeveless tunic, heavy boots, leather gloves. Intimidating but slightly dopey expression. GBC 4-color palette. Top-down RPG, facing downward. Clean pixel art."

---

### Vex — The Small Robber

**Role:** Recurring antagonist. Boss (Chapter 8). The brains of the robber duo.

**Physical Description:**
Small, wiry, quick. Vex is barely taller than Finn. He wears a dark purple hooded cloak that obscures most of his face — only a pointed chin, thin-lipped smirk, and sharp, darting eyes are visible. Under the cloak, he wears fitted dark clothing and soft-soled boots designed for stealth. He carries a satchel of gadgets: smoke pellets, tripwire, caltrops.

**Personality:**
Cunning, sarcastic, cowardly when cornered. Vex is the planner — he scouts targets, designs escape routes, and handles the "delicate" work. He is genuinely clever and enjoys outsmarting people, which makes him dismissive of Finn and Barnaby... until they keep catching up. He works for Vesper willingly and knows exactly what happens to the dragons. He doesn't care.

**Backstory:**
A professional thief and con artist. Vex has worked for Vesper for years and is her most reliable field agent. He recruited Grick as muscle.

**Dialogue Samples:**
1. "You're still following me? Cute. Persistent, but cute."
2. "Grick can barely tie his boots. I do the thinking, kid. And I think you should go home."
3. "Madame Vesper doesn't take prisoners. She takes specimens. You understand the difference?"
4. "Fine. FINE. You want to fight? Let's see how clever you really are."

**Animation States:**
| State | Description |
|-------|-------------|
| idle_down | Standing with arms crossed, cloak billowing |
| walk_down / walk_left / walk_right | 2-frame quick, darting walk |
| throw_smokebomb | Arm flick, puff of smoke |
| set_trap | Crouching, fiddling with device |
| dodge | Quick sidestep, afterimage |
| defeated | Stumbling back, hood fallen |
| flee | Running away at full speed |

**Sprite Size:** 16×16

**GBC Sprite Palette:**
| Slot | Role | Hex | Color |
|------|------|-----|-------|
| 0 | Transparent | — | — |
| 1 | Skin / inner cloak | `#C8B8A8` | Pale |
| 2 | Cloak | `#584078` | Dark purple |
| 3 | Hood shadow / outlines | `#201828` | Deep plum-black |

**Pixel Art Generation Prompt:**
"16×16 pixel sprite of a small, wiry figure in a dark purple hooded cloak. Only pointed chin and sharp eyes visible under hood. Stealthy, sinister but not monstrous. GBC 4-color palette. Top-down RPG, facing downward. Clean pixel art."

---

### Madame Vesper — The Antagonist

**Role:** Main villain. Final boss (Chapter 8). Drives the entire plot.

**Physical Description:**
A tall, elegant woman who appears to be in her 40s but is actually much older — sustained by trace amounts of stolen heartfire. She has silver-white hair swept into an elaborate updo, piercing violet eyes, and high cheekbones. She wears a long, gilded black coat with golden bird-cage embroidery (the Gilded Menagerie insignia), black gloves, and a crystal brooch at her throat that glows faintly with stored heartfire. She is beautiful in a cold, porcelain way — the kind of beauty that comes from refusing to let time touch you.

**Personality:**
Charismatic, brilliant, desperate, self-deceiving. Vesper is not a cackling villain — she is a woman who made one terrible choice twenty years ago and has spent every day since justifying it. She genuinely believes she is doing important work. She calls the dragons "subjects," the cages "enclosures," and the heartfire extraction "research." She is incapable of seeing herself as the villain because doing so would mean admitting that everything she's done — every dragon she's caged, every family she's devastated — was for nothing but vanity.

When her composure cracks, the desperation underneath is raw and real. She is terrified of growing old, of being forgotten, of dying.

**Backstory:**
Once a celebrated naturalist and explorer. Discovered ancient texts about Guardian Dragon heartfire and its life-sustaining properties. Became obsessed with immortality as her fame and youth faded. Built the Gilded Menagerie as a front for dragon trafficking and heartfire extraction. Has political connections that shield her from investigation.

**Dialogue Samples:**
1. "Ah. The children. I was wondering when you'd arrive. Please — sit. We should talk like civilized people."
2. "I've dedicated my life to understanding these creatures. You call it theft. I call it science."
3. "Do you know what it's like to feel time pulling at you? Every morning, a little less. A little weaker. A little closer to nothing. I REFUSE."
4. "Give me the Guardian's fire. Willingly. And every dragon in this room goes free. That's fair, isn't it? One flame for a hundred lives."
5. "NO! I will NOT be forgotten! I will not crumble and fade like — like NOTHING!"

**Animation States:**
| State | Description |
|-------|-------------|
| idle_down | Standing tall, hands clasped, composed |
| walk_down / walk_left / walk_right | 2-frame graceful glide-walk |
| gesture | Hand extended, making a point |
| command | Arm raised, directing minions |
| attack_beam | Brooch glows, energy beam fires forward |
| shield | Crystal barrier forms around her |
| teleport | Dissolve into particles, reform elsewhere |
| crystal_transform | Body encased in crystal (final phase) |
| defeated | Crumbling to knees, aging, frail |

**Sprite Size:** 16×24 (taller sprite to convey authority and presence)

**GBC Sprite Palette:**
| Slot | Role | Hex | Color |
|------|------|-----|-------|
| 0 | Transparent | — | — |
| 1 | Skin / hair / gold accents | `#E8D8C0` | Pale gold-ivory |
| 2 | Coat / dress | `#383040` | Dark charcoal-purple |
| 3 | Outlines / brooch glow | `#180820` | Deep black-violet |

**Pixel Art Generation Prompt:**
"16×24 pixel sprite of a tall, elegant villainess with silver-white hair in an updo, long gilded black coat with gold embroidery, crystal brooch at throat. Cold, regal beauty. GBC 4-color palette: pale gold-ivory, dark charcoal-purple, deep black-violet. Top-down RPG, facing downward. Clean pixel art."

---

### Gray Wardens — Vesper's Enforcers

**Role:** Standard enemy (Chapters 7–8). Vesper's masked soldiers.

**Physical Description:**
Masked figures in gray cloaks and leather armor. Each wears a featureless gray mask with narrow eye slits. They carry short staffs crackling with stored heartfire energy. They move in coordinated pairs.

**Personality:**
Silent and obedient. The Wardens are hired mercenaries, not true believers. They fight for pay. When Vesper falls, they scatter.

**Dialogue Samples:**
1. *(Silent — no dialogue in combat)*
2. "Halt. Restricted area." *(patrol encounter)*
3. "The Madame wants the dragon alive. The boy... is optional." *(overheard by Finn in captivity)*

**Animation States:**
| State | Description |
|-------|-------------|
| idle_down | Standing at attention, staff upright |
| walk_down / walk_left / walk_right | 2-frame patrol walk |
| attack_staff | Staff thrust forward, energy crackle |
| alert | Turning sharply, spotting player |
| defeated | Dissolving into gray mist |

**Sprite Size:** 16×16

**GBC Sprite Palette:**
| Slot | Role | Hex | Color |
|------|------|-----|-------|
| 0 | Transparent | — | — |
| 1 | Mask / inner cloak | `#B0A8A0` | Light gray |
| 2 | Cloak / armor | `#585858` | Medium gray |
| 3 | Staff / outlines | `#181818` | Dark gray-black |

**Pixel Art Generation Prompt:**
"16×16 pixel sprite of a masked soldier in gray cloak and leather armor, featureless gray mask, short energy staff. Menacing but anonymous. GBC 4-color palette: light gray, medium gray, dark gray-black. Top-down RPG, facing downward. Clean pixel art."

---

## STANDARD ENEMIES

---

### Cave Beetle

**Role:** Basic enemy. Mosshide Cave (Chapter 2).

**Physical Description:** A dark brown beetle the size of a dog, with a hard carapace and clicking mandibles. Glowing green spots on its back (bioluminescent).

**Personality:** Mindless. Patrols set paths. Charges when the player enters its detection range.

**Dialogue Samples:** N/A (non-speaking)

**Animation States:**
| State | Description |
|-------|-------------|
| idle | Stationary, mandibles clicking |
| walk | 2-frame scuttle |
| charge | Fast scuttle toward player |
| hurt | Flipped on back briefly |
| defeated | Puff of smoke, disappears |

**Sprite Size:** 16×8 (wide, low profile)

**GBC Sprite Palette:**
| Slot | Role | Hex | Color |
|------|------|-----|-------|
| 0 | Transparent | — | — |
| 1 | Bioluminescent spots | `#88E850` | Green glow |
| 2 | Carapace | `#685030` | Dark brown |
| 3 | Legs / outlines | `#282010` | Near-black brown |

**Pixel Art Generation Prompt:**
"16×8 pixel sprite of a large beetle with a dark brown carapace and glowing green spots on its back. Low, wide profile. GBC 4-color palette. Side view for platformer. Clean pixel art."

---

### Cave Bat

**Role:** Basic aerial enemy. Mosshide Cave (Chapter 2), Glimmer Caverns (Chapter 5).

**Physical Description:** A small brown bat with oversized ears and beady red eyes. Hangs from ceilings until disturbed, then swoops in an arc.

**Personality:** Territorial. Activates when the player passes beneath it.

**Dialogue Samples:** N/A

**Animation States:**
| State | Description |
|-------|-------------|
| hanging | Upside-down, wings folded |
| swoop | Wings spread, diving arc |
| fly | 2-frame flapping loop |
| defeated | Spirals away off-screen |

**Sprite Size:** 16×8 (small)

**GBC Sprite Palette:**
| Slot | Role | Hex | Color |
|------|------|-----|-------|
| 0 | Transparent | — | — |
| 1 | Inner wings / ears | `#C8A878` | Tan |
| 2 | Fur / wing membrane | `#705838` | Brown |
| 3 | Eyes / outlines | `#301810` | Dark brown |

**Pixel Art Generation Prompt:**
"16×8 pixel sprite of a small bat with oversized ears and red eyes. Wings spread in flight. GBC 4-color palette. Side view for platformer. Clean pixel art."

---

### Forest Slime

**Role:** Basic ground enemy. Briarwood Forest (Chapter 3).

**Physical Description:** A round, wobbling blob of translucent green slime with two dot eyes. About knee-high to Finn. Leaves a trail of harmless goo.

**Personality:** Slow, bouncy, persistent. Hops toward the player at a steady pace.

**Dialogue Samples:** N/A

**Animation States:**
| State | Description |
|-------|-------------|
| idle | Wobbling in place |
| hop | Squash-and-stretch bounce forward |
| split | Divides into two smaller slimes (large variant only) |
| defeated | Pops with a splat |

**Sprite Size:** 16×16

**GBC Sprite Palette:**
| Slot | Role | Hex | Color |
|------|------|-----|-------|
| 0 | Transparent | — | — |
| 1 | Highlights / shine | `#C8F8A0` | Pale green |
| 2 | Body | `#58A830` | Medium green |
| 3 | Eyes / outline / shadow | `#204010` | Dark green |

**Pixel Art Generation Prompt:**
"16×16 pixel sprite of a round, translucent green slime blob with two simple dot eyes. Cute but goopy. GBC 4-color palette. Top-down view. Clean pixel art."

---

### Thorn Sprite

**Role:** Ranged enemy. Briarwood Forest (Chapter 3), Windhollow Heights (Chapter 6).

**Physical Description:** A tiny plant creature — a cluster of thorny vines shaped into a vaguely humanoid form with glowing yellow eyes. It is rooted in place and launches thorn projectiles.

**Personality:** Stationary. Fires at intervals. Cannot be moved.

**Dialogue Samples:** N/A

**Animation States:**
| State | Description |
|-------|-------------|
| idle | Swaying slightly |
| fire | Arm-vine recoils, thorn projectile launches |
| defeated | Withers and crumbles |

**Sprite Size:** 16×16

**GBC Sprite Palette:**
| Slot | Role | Hex | Color |
|------|------|-----|-------|
| 0 | Transparent | — | — |
| 1 | Eyes / flower highlights | `#F8E040` | Yellow |
| 2 | Vines / leaves | `#407820` | Forest green |
| 3 | Thorns / outlines | `#283010` | Dark green-black |

**Pixel Art Generation Prompt:**
"16×16 pixel sprite of a small thorny plant creature with vine arms and glowing yellow eyes. Stationary, hostile plant monster. GBC 4-color palette. Top-down view. Clean pixel art."

---

### River Snapper

**Role:** Aquatic enemy. Riverbend rapids (Chapter 4).

**Physical Description:** An aggressive fish with blue-silver scales, a jutting lower jaw, and sharp fins. Leaps out of the water in an arc, splashes back down.

**Personality:** Territorial. Jumps from the water at set intervals along fixed arcs.

**Dialogue Samples:** N/A

**Animation States:**
| State | Description |
|-------|-------------|
| leap | Arcing jump out of water |
| splash | Impact with water surface |

**Sprite Size:** 16×8

**GBC Sprite Palette:**
| Slot | Role | Hex | Color |
|------|------|-----|-------|
| 0 | Transparent | — | — |
| 1 | Belly / highlights | `#D0E0F8` | Pale silver-blue |
| 2 | Scales | `#3868B0` | Blue |
| 3 | Fins / outlines | `#182848` | Dark navy |

**Pixel Art Generation Prompt:**
"16×8 pixel sprite of an aggressive leaping fish with blue-silver scales and sharp fins. Mid-jump pose. GBC 4-color palette. Side view. Clean pixel art."

---

### Crystal Spider

**Role:** Mid-tier enemy. Glimmer Caverns (Chapter 5).

**Physical Description:** A spider made of semi-transparent crystal, with eight faceted legs and a glowing core. It is the size of a dinner plate and skitters across walls and ceilings.

**Personality:** Ambush predator. Clings to walls and drops on the player. Moves quickly in short bursts.

**Dialogue Samples:** N/A

**Animation States:**
| State | Description |
|-------|-------------|
| cling | Attached to wall, motionless |
| drop | Falling from ceiling |
| skitter | Fast 2-frame run |
| defeated | Shatters into crystal fragments |

**Sprite Size:** 16×16

**GBC Sprite Palette:**
| Slot | Role | Hex | Color |
|------|------|-----|-------|
| 0 | Transparent | — | — |
| 1 | Crystal highlights | `#E0F0F8` | Ice white |
| 2 | Crystal body | `#68A8D8` | Light blue |
| 3 | Core / outlines | `#283858` | Dark blue-gray |

**Pixel Art Generation Prompt:**
"16×16 pixel sprite of a crystalline spider with faceted legs and a glowing core. Semi-transparent, icy appearance. GBC 4-color palette. Side view. Clean pixel art."

---

### Gale Hawk

**Role:** Aerial enemy. Windhollow Heights (Chapter 6). Also a mini-boss variant.

**Physical Description:** A large bird of prey with slate-gray feathers, a hooked beak, and piercing yellow eyes. Wingspan wider than Finn is tall. Creates small gusts when it flaps.

**Personality:** Aggressive, territorial. Swoops in repeating patterns. The mini-boss variant is larger and more aggressive.

**Dialogue Samples:** N/A

**Animation States:**
| State | Description |
|-------|-------------|
| glide | Wings spread, circling |
| swoop | Dive toward player |
| flap_gust | Heavy wingbeat, pushback effect |
| defeated | Tumbles off-screen |

**Sprite Size:** 16×16 (standard), 16×24 (mini-boss variant)

**GBC Sprite Palette:**
| Slot | Role | Hex | Color |
|------|------|-----|-------|
| 0 | Transparent | — | — |
| 1 | Chest / beak tip | `#E0D8C8` | Cream |
| 2 | Feathers | `#687078` | Slate gray |
| 3 | Beak / talons / outlines | `#282830` | Dark gray |

**Pixel Art Generation Prompt:**
"16×16 pixel sprite of a large hawk with slate-gray feathers, hooked beak, and yellow eyes. Wings spread in an attacking dive. GBC 4-color palette. Side view. Clean pixel art."

---

### Bog Frog

**Role:** Ground enemy. Thornmire Swamp (Chapter 7).

**Physical Description:** An oversized frog with mottled brown-green skin and bulging orange eyes. It is the size of a watermelon. Attacks by launching its sticky tongue.

**Personality:** Ambush. Sits still in murky water, tongue-strikes when the player is in range.

**Dialogue Samples:** N/A

**Animation States:**
| State | Description |
|-------|-------------|
| idle | Sitting in water, eyes above surface |
| tongue_attack | Tongue extends forward rapidly |
| hop | Single large jump |
| defeated | Pops into the water with a splash |

**Sprite Size:** 16×16

**GBC Sprite Palette:**
| Slot | Role | Hex | Color |
|------|------|-----|-------|
| 0 | Transparent | — | — |
| 1 | Eyes / belly | `#D8C060` | Dull yellow |
| 2 | Skin | `#507038` | Brown-green |
| 3 | Spots / outlines | `#283018` | Dark swamp green |

**Pixel Art Generation Prompt:**
"16×16 pixel sprite of a large mottled brown-green frog with bulging orange eyes, sitting in murky water. GBC 4-color palette. Top-down view. Clean pixel art."

---

### Will-o'-Wisp

**Role:** Hazard / enemy. Thornmire Swamp (Chapter 7).

**Physical Description:** A floating orb of pale blue-white light with a wispy tail. Drifts through the air in lazy figure-eights. Contact damages the player. Cannot be defeated — must be avoided.

**Personality:** Aimless. Follows pre-set paths. Not hostile by nature but harmful on contact.

**Dialogue Samples:** N/A

**Animation States:**
| State | Description |
|-------|-------------|
| float | Bobbing, pulsing glow, drifting along path |
| flare | Brightness increases briefly (warning before path change) |

**Sprite Size:** 8×8

**GBC Sprite Palette:**
| Slot | Role | Hex | Color |
|------|------|-----|-------|
| 0 | Transparent | — | — |
| 1 | Core | `#F8F8F8` | White |
| 2 | Glow | `#88C8F8` | Pale blue |
| 3 | Wisp trail | `#385878` | Blue-gray |

**Pixel Art Generation Prompt:**
"8×8 pixel sprite of a floating orb of pale blue-white light with a wispy tail. Ethereal, ghost-like. GBC 4-color palette. Clean pixel art."

---

### Heartfire Sentry

**Role:** Mid-tier enemy. Vesper's Keep (Chapter 8).

**Physical Description:** A small, mechanical construct — a golden birdcage on spider-like legs, with a captured spark of heartfire inside that it uses as a weapon. The Gilded Menagerie insignia is stamped on its side.

**Personality:** Patrol enemy. Walks set routes, fires heartfire bolts at the player when in range.

**Dialogue Samples:** N/A

**Animation States:**
| State | Description |
|-------|-------------|
| walk | 2-frame mechanical walk |
| fire | Cage opens, heartfire bolt launches |
| alert | Turns toward player, legs stiffen |
| defeated | Collapses, heartfire spark floats free |

**Sprite Size:** 16×16

**GBC Sprite Palette:**
| Slot | Role | Hex | Color |
|------|------|-----|-------|
| 0 | Transparent | — | — |
| 1 | Heartfire / gold accents | `#F8D048` | Gold |
| 2 | Cage / body | `#987830` | Bronze |
| 3 | Legs / outlines | `#382808` | Dark bronze |

**Pixel Art Generation Prompt:**
"16×16 pixel sprite of a mechanical golden birdcage on spider-like metal legs, with a glowing spark inside. Steampunk-lite construct. GBC 4-color palette. Side view. Clean pixel art."

---

## BOSS CHARACTERS

Full attack patterns, phases, and arena descriptions are in **07_bosses.md**. This section covers character-level details only.

---

### Crystal Golem (Boss — Chapter 5)

**Role:** Area boss. Glimmer Caverns. Barnaby fight.

**Physical Description:** A towering humanoid figure (fills most of the screen vertically) made of interlocking crystals — amethyst, quartz, and citrine. Its "eyes" are two deep-set gems that glow orange. Its joints are exposed crystal clusters that glow when heated. It moves with heavy, grinding steps. Ancient mining runes are carved into its chest.

**Personality:** Not truly alive — it's an ancient mining automaton, awakened by the disruption in the caverns. It has no malice, only a directive: protect the caverns.

**Dialogue Samples:** N/A (non-speaking — communicates through rumbles and crystal chimes)

**Animation States:**
| State | Description |
|-------|-------------|
| idle | Standing, crystals pulsing |
| walk | Heavy step, screen shake |
| slam | Both arms raised, smash down |
| sweep | Arm swings horizontally |
| overheat | Joints glow red, steam venting |
| crumble | Pieces fall away, collapse |

**Sprite Size:** 32×32 (large boss sprite, composed of multiple actor tiles)

**GBC Sprite Palette:**
| Slot | Role | Hex | Color |
|------|------|-----|-------|
| 0 | Transparent | — | — |
| 1 | Crystal highlights | `#E8D0F8` | Pale lavender |
| 2 | Crystal body | `#8868B8` | Purple |
| 3 | Runes / joints / outlines | `#302048` | Deep purple |

**Pixel Art Generation Prompt:**
"32×32 pixel sprite of a massive humanoid golem made of purple and gold crystals. Glowing orange eyes, exposed crystal joints, ancient runes on chest. Imposing but not evil. GBC 4-color palette. Front-facing for boss arena. Clean pixel art."

---

### Bog Shade (Boss — Chapter 7)

**Role:** Area boss. Thornmire Swamp. Barnaby fight.

**Physical Description:** A creature of living swamp muck — a shifting, amorphous mass of dark water, mud, and tangled roots that vaguely forms a hulking shape. Its "head" is a tangle of roots with two glowing red eyes. At its center is a corrupted crystal (planted by Vesper) that animates it. It rises from the swamp water and reforms when damaged.

**Personality:** Not naturally occurring — created by Vesper's corrupted crystal to guard the approach to her Keep. It is hostile and relentless but not intelligent.

**Dialogue Samples:** N/A (non-speaking — groans and gurgles)

**Animation States:**
| State | Description |
|-------|-------------|
| rise | Emerging from swamp water |
| idle | Shifting, dripping mass |
| slam | Arm-like tendril crashes down |
| wave | Sends wave of swamp muck across arena |
| reform | Sinks into water, rises in new position |
| core_exposed | Muck recedes, crystal visible |
| destroyed | Crystal shatters, muck collapses into water |

**Sprite Size:** 32×32 (large boss, composed of multiple tiles)

**GBC Sprite Palette:**
| Slot | Role | Hex | Color |
|------|------|-----|-------|
| 0 | Transparent | — | — |
| 1 | Crystal core / eyes | `#F85030` | Angry red |
| 2 | Muck / roots | `#506030` | Swamp brown-green |
| 3 | Deep shadow / outline | `#182010` | Near-black green |

**Pixel Art Generation Prompt:**
"32×32 pixel sprite of an amorphous swamp creature made of dark mud and tangled roots, with glowing red eyes and a red crystal core visible in its center. Monstrous, dripping. GBC 4-color palette. Front-facing for boss arena. Clean pixel art."

---

### Madame Vesper — Crystal Form (Final Boss Phase 3)

**Role:** Final boss, third phase. Vesper's Keep Extractor Room. Dual-character fight.

**Physical Description:** Vesper, having channeled all remaining stolen heartfire into herself, transforms into **Crystal Vesper** — her body encased in jagged, translucent crystal armor. Her eyes glow white-hot. Her hair floats as if weightless. Crystal wings erupt from her back. She floats above the ground. She is terrifying and tragic — a woman literally consuming herself to avoid death.

**Personality:** Desperate, unhinged, grieving. In this form, Vesper has lost her composure entirely. She screams, pleads, and attacks with reckless force. She is no longer the composed villain — she is a frightened person lashing out.

**Dialogue Samples:**
1. "I WILL NOT FADE! I WILL NOT BE FORGOTTEN!"
2. "You don't understand — you're CHILDREN! You have all the time in the world! I have NOTHING!"
3. "Just... give me... the fire... please..."

**Animation States:**
| State | Description |
|-------|-------------|
| float | Hovering, crystal wings spread |
| energy_arc | Sweeping beam attack |
| crystal_rain | Summons crystal shards from above |
| shatter_armor | Crystal pieces break off when hit |
| stagger | Exposed, vulnerable moment |
| final_collapse | Crystal shatters, reverts to human form, falls |

**Sprite Size:** 32×32 (large boss, composed of multiple tiles)

**GBC Sprite Palette:**
| Slot | Role | Hex | Color |
|------|------|-----|-------|
| 0 | Transparent | — | — |
| 1 | Crystal highlights / eyes | `#F8F0F8` | White |
| 2 | Crystal armor | `#A878C8` | Violet |
| 3 | Inner shadow / outlines | `#301848` | Deep purple |

**Pixel Art Generation Prompt:**
"32×32 pixel sprite of a woman encased in jagged crystal armor, floating with crystal wings, glowing white eyes, hair floating weightlessly. Tragic, powerful, desperate. GBC 4-color palette: white highlights, violet crystal, deep purple shadows. Front-facing for boss arena. Clean pixel art."

---

## MINOR NPCs

These characters appear in specific scenes and serve functional or world-building roles. They share generic NPC sprite templates where noted.

---

### Tommy — Pawsville Kid

**Role:** Minor NPC. Tells Finn about Mosshide Cave entrance. Chapter 1.

**Physical Description:** A young boy (8–9) with a blue cap and overalls. Always has a stick he pretends is a sword.

**Dialogue Samples:**
1. "My big brother says there's a cave past the old mill that goes all the way through the hill!"
2. "Are you really going in there? Can I come? ...My mom says no. But you should totally go."
3. "Bring me back a cool rock!"

**Sprite Size:** 16×16 | **Palette:** Shares Finn's palette slot (recolored: blue cap instead of bandana)

---

### Nessa — Riverbend Innkeeper

**Role:** Minor NPC. Provides information about missing dragons in Riverbend. Chapter 4.

**Physical Description:** A stout woman with curly auburn hair and a flour-dusted apron. Runs the riverside inn.

**Dialogue Samples:**
1. "Three dragons gone this month alone. People are frightened."
2. "That Gilded Menagerie came through here. Pretty show. But something about it didn't sit right."
3. "You two be careful out there. The river doesn't forgive mistakes."

**Sprite Size:** 16×16 | **Palette:** Shares Laurel's palette slot

---

### Flint — Windhollow Dragon Handler

**Role:** Minor NPC. Works at the sanctuary under Ember. Chapter 6.

**Physical Description:** A lanky teenage boy with straw-blond hair and permanent soot marks on his face. Enthusiastic about dragons to a borderline-obsessive degree.

**Dialogue Samples:**
1. "Ember's been running this place since she was fourteen. Don't tell her I said this, but she's kind of terrifying."
2. "A Guardian Dragon? HERE? In our sanctuary? Can I — can I touch him? Just once?"
3. "The Gilded Menagerie took two of our yearlings last spring. Ember tracked them for a week."

**Sprite Size:** 16×16 | **Palette:** Shares Milo's palette slot (recolored)

---

### Captured Dragons (Group)

**Role:** NPCs found in Glimmer Caverns (Chapter 5) and Vesper's Keep (Chapter 8). Various baby dragons of different colors, held in cages.

**Physical Description:** Small dragons of various hues — a blue one, an orange one, a white one. Similar body shape to Pip and Barnaby but with distinct colorations. Weakened, scared, but hopeful when rescued.

**Dialogue Samples (Blue Dragon — Glimmer Caverns):**
1. "Are you... are you here to help us?"
2. "The scary lady's helpers bring us here. Then a boat takes us away."
3. "They talked about a big collection. Somewhere in the mountains, past the high places."

**Sprite Size:** 8×8 each (same template as Pip, palette-swapped)

**GBC Palettes:**
- **Blue Dragon:** `#B8D8F8` / `#3878C0` / `#182858`
- **Orange Dragon:** `#F8D0A0` / `#D87828` / `#682808`
- **White Dragon:** `#F0F0F0` / `#A8A8B0` / `#383840`
