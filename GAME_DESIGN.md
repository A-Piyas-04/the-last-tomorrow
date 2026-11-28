# THE LAST TOMORROW

> Somewhere in the future, the world has ended. Somewhere in the past, someone is making sure it does.

**Game Design Document (GDD) · Original concept · v1.0**

![World across five eras](assets/world-eras.svg)

## 1. Executive concept

| Attribute | Design target |
|---|---|
| Genre | 2D narrative-driven time-travel action-adventure platformer |
| World | Interconnected historical versions of the same city and surrounding regions |
| Tone | Mystery, adventure, emotional stakes, occasional unease |
| Main campaign | 8 chapters, 32 levels, approximately 10–14 hours |
| Structure | Guided main story with ability-gated optional routes, revisitable locations and multiple endings |
| Core fantasy | Learn to control time, uncover erased histories, and decide what deserves a future |

### Design pillars

- **Earn the extraordinary:** begin with ordinary movement; introduce powers individually through story events.
- **Curiosity before capability:** show inaccessible places and unexplained objects long before the player can use them.
- **Time is gameplay:** manipulating history changes movement, combat, puzzles, exploration and narrative consequences.
- **Teach, practice, combine, master:** introduce every mechanic in a safe situation, reinforce it, then combine it with existing skills.
- **Respect the player's time:** no artificial real-world waiting, mandatory grinding or repetitive filler. Slow progression means meaningful pacing, not delayed gratification for its own sake.
- **A living world:** environments and NPCs change in response to historical events; returning to an old area should feel rewarding.

## 2. Narrative premise and prologue

The year is 2186. Humanity has never successfully invented time travel. At least, that is what everyone believes.

Elias Vale, a 23-year-old railway maintenance worker in the industrial city of Veyra, lives with his younger sister Nora. He is not a soldier, scientist or chosen hero. He repairs electrical systems, tracks and neglected machinery for a living.

The game opens with an ordinary morning. Elias wakes up, talks with Nora, leaves their apartment, buys breakfast, speaks to neighbours and travels to work. This sequence naturally teaches walking, jumping and interacting with people.

While repairing the underground railway, he discovers a sealed tunnel absent from every official map. Inside a room he finds a backwards-running clock, a photograph of himself as an old man, a damaged mechanical wrist device, and a handwritten warning:

> Elias, when the clock stops, do not go home.  
> You have made that mistake before.

The city shakes. Lights go out. Clocks stop. People become motionless. For seven seconds, Elias alone can move. When time resumes, an entire district has vanished. An ancient forest occupies its place. His apartment and sister are gone; nobody remembers that the district ever existed. Only Elias remembers Nora, and her drawing survives the change.

The damaged device activates: **TEMPORAL SYNCHRONIZATION: 3%.**

The real journey begins.

## 3. World and historical eras

![Five historical environments](assets/world-eras.svg)

| Era | Environment and purpose | Availability |
|---|---|---|
| 1486 — The Forgotten Age | Forests, rivers, settlements, temples and ancient underground structures; hides unexpectedly advanced knowledge | Chapter 3 |
| 1986 — The Industrial Age | Factories, railways, mechanical infrastructure and the foundations of Veyra | Chapter 2 |
| 2186 — The Present | Functioning futuristic city with unexplained temporal anomalies | Start |
| 2286 — The Silent Future | Abandoned city; machines continue operating, but humanity has vanished | Chapter 4 |
| Unknown — The Unwritten Tomorrow | Impossible architecture, incomplete histories and erased people outside conventional time | Chapter 7 |

These are not five unrelated worlds. Important locations recur across eras: a village becomes a station, then a tower, then a ruin. Different periods provide different inhabitants, traversal routes, hazards and secrets.

## 4. Characters

| Character | Role and development |
|---|---|
| Elias Vale | Protagonist; tries to recover his sister and eventually confronts his own role in the catastrophe |
| Nora Vale | Younger sister; missing at first, eventually challenges Elias's assumptions about rescue and sacrifice |
| Mara | Railway mechanic from 1986; repairs the device, establishes the workshop and becomes an ally |
| Orin | Historian from 1486; documents anomalies and reveals knowledge that should not exist in his era |
| Echo | Child encountered across centuries, drawing future places; different versions belong to erased histories |
| The Curator | Governing intelligence of the Continuity Institute; believes dangerous timelines must be removed |
| The Traveller | Masked helper leaving warnings and equipment; revealed to be an older Elias |

Relationships grow through actions, optional conversations and revisits. Characters may change allegiance or reveal unexpected motives. Avoid exposition dumps.

## 5. Campaign progression

![Chapter and ability progression](assets/progression.svg)

### Chapter 1 — The Missing District (Levels 1–4; ~60 minutes)

![Present-day railway and anomaly](assets/chapter-1.svg)

Police insist the district never existed. Photos have changed. Nora's drawing is the only evidence. Elias investigates tunnels, rooftops, maintenance shafts and damaged industrial infrastructure.

| Level | Experience |
|---|---|
| 1. An Ordinary Morning | Movement, jumping, NPC interactions and emotional connection with Nora |
| 2. Below the Tracks | Climbing, environmental puzzles, discovery of the device |
| 3. Seven Seconds | Escape the catastrophe, introduction to hazards and basic combat |
| 4. The Missing District | First temporal puzzles and Moment Freeze unlock |

**Unlock: Moment Freeze.** Stop one small mechanical object for three seconds, such as a rotating platform when it is horizontal. Earlier rooms contain strange doors, moving machinery and unreachable platforms.

**Cliffhanger:** a security recording shows Nora being taken through a doorway that appeared 200 years before she was born.

### Chapter 2 — Yesterday's Footprints (Levels 5–8; ~90 minutes)

![Industrial railway workshop](assets/chapter-2.svg)

Elias accidentally travels to 1986 and cannot immediately return. Mara, a railway mechanic investigating underground energy readings, helps repair his device and establishes a workshop. The mysterious room predates the modern city.

| Level | Experience |
|---|---|
| 5. Two Hundred Years Earlier | First scripted era transition |
| 6. The Ironworks | Wall jumping and machinery platforming |
| 7. The Broken Railway | Controlled switching between past and present |
| 8. The First Experiment | First major boss; apply freezing and shifting |

**Unlock: Era Shift.** Switch between 1986 and 2186 within designated temporal zones. Cross intact past bridges, then return to present-day routes. Airborne shifts are reserved for later.

![Cross-era bridge mechanic](assets/era-shift.svg)

**Cliffhanger:** the wrist device carries Elias's signature and a manufacturing date of 2246, sixty years after his original present.

### Chapter 3 — The Buried Century (Levels 9–12; ~90 minutes)

![Ancient forest and observatory](assets/chapter-3.svg)

A temporal accident sends Elias to 1486. Ancient people describe anomalies as moments when the world remembers events that have not happened yet. Orin has spent his life documenting them. Echo, a child drawing future buildings, recognizes Elias immediately.

| Level | Experience |
|---|---|
| 9. Before the City | Natural platforming, rivers, wildlife |
| 10. The Forgotten Village | Small environmental cause-and-effect puzzles |
| 11. Beneath the Mountain | Time Echo recording and playback |
| 12. The Sleeping Observatory | Multi-stage puzzles and ancient guardian encounter |

**Unlock: Time Echo.** Record five seconds of movement and replay it as a temporary duplicate. An echo can hold a pressure plate while Elias crosses a gate; later upgrades enable additional interactions, combat and multiple echoes.

![Time Echo cooperation](assets/time-echo.svg)

**Cliffhanger:** Orin shows a drawing of hundreds of people disappearing, titled *The First Correction*.

### Chapter 4 — A World Without Us (Levels 13–16; ~100 minutes)

![Silent future city](assets/chapter-4.svg)

Elias expects an advanced civilization capable of answering his questions. Instead, he finds meals on tables, functioning traffic lights and announcements for passengers who never arrive. Humanity was removed from history, not killed by an ordinary catastrophe.

The Continuity Institute developed a system to eliminate dangerous historical events. It began by preventing disasters, but eventually erased people, cities and generations in pursuit of a safe future.

| Level | Experience |
|---|---|
| 13. Nobody Left | Explore the empty future |
| 14. The Automated City | Advanced machinery and robotic enemies |
| 15. Falling Upwards | Restore platforms and mechanisms |
| 16. The Last Human Signal | Major boss and evidence of Nora's location |

**Unlock: Local Reversal.** Reverse the recent state of a selected object: restore a collapsed bridge, return a fallen elevator to its earlier position or eventually reverse selected enemy actions.

![Local reversal](assets/reversal.svg)

**Cliffhanger:** Elias sees a recording of himself working at the Institute. In another history, he helped create the catastrophe.

### Chapter 5 — The Other Elias (Levels 17–20; ~90 minutes)

![Two versions of Elias](assets/chapter-5.svg)

The Traveller reveals himself as an older Elias. In his original timeline, Nora died in a railway accident. He invented a way to prevent her death, but the rescue caused historical contradictions. The Institute responded by removing events and populations. Repeated attempts created more versions of Elias. The playable Elias is merely the latest.

| Level | Experience |
|---|---|
| 17. The Familiar Stranger | Track the Traveller through old routes |
| 18. A Life Repeated | Airborne era shifts and combat echoes |
| 19. Through the Fault | Phase Dash tutorial and traversal |
| 20. The Other Side | Combine powers against a Paradox Hunter |

**Unlock: Phase Dash.** Briefly desynchronize from the world to pass through marked unstable barriers. Not all walls are traversable. Later directional and airborne upgrades expand movement.

![Phase Dash](assets/phase-dash.svg)

**Cliffhanger:** Nora is alive in a timeline currently being erased.

### Chapter 6 — The Necessary Ending (Levels 21–24; ~100 minutes)

![Historical archive and Continuity Institute](assets/chapter-6.svg)

The Curator is not simply evil. Its objective is preserving civilization, and it calculates that Elias's repeated attempts threaten every stable timeline. It offers a choice: surrender the device and restore a history where Nora died, or risk millions of lives. Elias searches for a third possibility.

| Level | Experience |
|---|---|
| 21. The Offer | Learn the Curator's rationale |
| 22. Roots of a Disaster | Investigate a historical intervention |
| 23. The Weight of a Choice | Unlock permanent authored historical changes |
| 24. The Erasure Vault | Discover erased timelines |

**Unlock: Causal Manipulation.** Change selected historical events with lasting consequences. Preserve a building, save an NPC whose descendants later appear, or alter a river to reveal a future route. Not every change is beneficial.

![Historical branching consequences](assets/causality.svg)

**Cliffhanger:** the Curator has failed to fully destroy an entire collection of erased histories. Nora is inside them.

### Chapter 7 — The Unwritten Tomorrow (Levels 25–28; ~100 minutes)

![Overlapping civilizations outside time](assets/chapter-7.svg)

Elias enters a region outside conventional history: medieval stairs lead into future laboratories, and railways cross floating ruins. Erased people live here without a way home. Echo is not immortal; each child Elias encountered belongs to a different erased history, leaving drawings in the hope that someone will connect them.

| Level | Experience |
|---|---|
| 25. Beyond the Calendar | Explore impossible architecture |
| 26. The Children of Yesterday | Discover Echo's identity and rescue erased characters |
| 27. Two Worlds at Once | Unlock Dual Reality |
| 28. What Nora Wants | Reunite with Nora and discover a new solution |

**Unlock: Dual Reality.** Temporarily bring parts of two periods into existence simultaneously. Connect a past ladder to a future platform or power a gate with machinery from another century.

![Dual Reality](assets/dual-reality.svg)

Nora remembers repeated failed rescues. She tells Elias:

> You keep trying to bring me back to your world. Why haven't you asked whether I want that world back?

She refuses to sacrifice others for her own existence. Together they realize the Curator's fundamental assumption — only one history can survive — may be wrong. Erased histories could exist independently.

### Chapter 8 — One Last Second (Levels 29–32; ~120 minutes)

![The Continuity Engine](assets/chapter-8.svg)

Elias and Nora reach the original Continuity Engine through distorted versions of familiar locations: station, apartment, tunnel and bridge. The player has no new major ability to learn; this chapter tests mastery.

| Level | Experience |
|---|---|
| 29. Home, Again | Revisit altered opening locations |
| 30. The Last Railway | Multi-era pursuit and traversal |
| 31. The Original Error | Reach the Engine and assemble the evidence |
| 32. One Last Second | Four-phase final encounter and ending |

**Final boss: The Curator**

| Phase | Challenge |
|---|---|
| Correction | Avoid arena sections being erased |
| Contradiction | Shift eras to access vulnerable components |
| Recursion | Coordinate echoes, movement, reversal and dash |
| Continuity | Traverse collapsing terrain and restore chosen fragments |

The finale is not a large health bar: dismantling the Curator's control requires platforming, combat and puzzle-solving.

### Endings

- **A — Acceptance:** restore a single stable timeline; Nora dies in the original accident. Elias retains his memories and accepts his loss.
- **B — A World for Two:** rescue Nora into an isolated history; other erased histories remain inaccessible.
- **C — The Last Tomorrow (true ending):** discover sufficient evidence, rescue key characters and unlock independent histories. The Engine becomes a bridge instead of a deletion system. Nora chooses to explore with Elias.

Optional clues should be discoverable through meaningful exploration rather than opaque collectible quotas; players can return before committing to the ending.

## 6. Complete ability progression

![Ability progression timeline](assets/progression.svg)

| Level | Unlock | Initial capability |
|---:|---|---|
| 1 | Movement | Run, jump, interact; climbing introduced in level 2 |
| 3 | Combat | Basic baton attack and dodge |
| 4 | Moment Freeze | One small object, three seconds |
| 6 | Wall Jump | Advanced vertical traversal |
| 7 | Era Shift | Two eras, fixed temporal zones |
| 11 | Time Echo | Five-second movement recording |
| 15 | Local Reversal | Restore recent state of simple objects |
| 19 | Phase Dash | Short dash through marked barriers |
| 23 | Causal Manipulation | Authored, persistent historical interventions |
| 27 | Dual Reality | Temporary overlap of selected era geometry |

No four consecutive levels should offer essentially the same experience. Between major powers, introduce smaller upgrades, enemies, new puzzle variations and story discoveries. The level numbers are design gates, not XP requirements.

### Ability upgrades

| Ability | Initial | Intermediate | Advanced |
|---|---|---|---|
| Moment Freeze | 3 seconds, one small object | Larger objects, 5 seconds | Two targets; optional duration extension |
| Era Shift | Fixed zones | Mobile shifting in supported rooms | Airborne shifts (Chapter 5) |
| Time Echo | 5 seconds | 10 seconds and richer interactions | Two simultaneous echoes |
| Local Reversal | Simple objects | Larger mechanisms | Selected enemy actions |
| Phase Dash | Short horizontal dash | Longer range | Directional airborne dash |
| Dual Reality | One overlapping object | Multiple connected objects | Complex combinations |

![Moment Freeze skill tree](assets/skill-tree.svg)

Core abilities are story rewards. Optional upgrades cost Temporal Shards earned from exploration and challenges, not repeated enemy grinding. Higher tiers require story progress. The Freeze tree offers duration (5 then 7 seconds), capacity (heavy objects then two targets), precision (lower strain then faster recast). Balance the tree so required puzzles never depend on optional upgrades.

## 7. Core gameplay mechanics

### 7.1 Temporal momentum

Freeze a rising elevator halfway up, jump onto it, then release it to resume motion. Later use a dash to reach a higher ledge. Frozen objects preserve their previous motion state; resuming motion should be predictable and telegraphed. No uncontrolled physics explosions.

### 7.2 Cross-era platforming

![Cross-era platform layouts](assets/cross-era.svg)

The same room changes geometry with each era. The past may contain wooden walkways; the present may offer steel infrastructure; the future may expose passages through collapsed walls. Later, jump off a present rooftop, shift midair onto a past platform, then travel to the future to enter an exposed passage. Preserve position and momentum where safe; preview destination occupancy, and reject shifts that would place Elias inside solid geometry.

### 7.3 Historical gardening

A seemingly insignificant seed can be planted in a designated past location; centuries later its tree opens a climbing route. Other authored events include diverting water, preserving structures and helping settlements. Early chapters introduce small reversible examples; Chapter 6 opens larger persistent historical choices. This distinction avoids making the late ability redundant.

### 7.4 Echo cooperation

Record an action sequence, replay it, climb onto a moving platform as the echo triggers a switch, freeze the platform, then create a second echo to unlock the exit. The player is effectively cooperating with their own past actions. The second-echo puzzle appears only after that upgrade is available, and optional upgrades cannot block the main story.

### 7.5 Temporal enemies

Some enemies have different states across eras. Restore a robot to an earlier, vulnerable mechanical state; evade a hunter that follows era shifts; distract enemies with echoes. Later enemies may target echoes. Visual cues should communicate exactly what is affected.

### 7.6 Timeline instability

![Temporal strain system](assets/strain.svg)

Powerful temporal abilities generate strain. Example starting balance: ability use adds 12 points, stabilization removes 18, and strain naturally decays. Under 50% the timeline is stable; 50–79% introduces visual distortion and caution; 80% or above temporarily locks advanced powers until recovery. Basic movement is always available. Required puzzles have guaranteed recovery opportunities and may use bespoke budgets. These are provisional tuning values, not final rules.

## 8. Combat and enemies

The initial maintenance baton supports basic attacks and dodges. Combat develops through temporal interactions rather than an overwhelming initial moveset.

| Phase | Combat evolution |
|---|---|
| Early | Basic attacks, jumping, dodging, environmental hazards |
| Chapter 2 | Freeze mechanical components and machinery |
| Chapter 3 | Distract enemies with echoes |
| Chapter 4 | Restore environmental objects during fights |
| Chapter 5 | Phase Dash through attacks and reposition |
| Chapter 6+ | Combine shifting, echoes, freezing and reversal |

![Enemy silhouette concepts](assets/enemies.svg)

| Enemy | First appearance | Distinguishing behavior |
|---|---|---|
| Maintenance Crawler | Ch. 1 | Slow robot teaching attacks and dodges |
| Iron Guardian | Ch. 2 | Armoured machine with freezable exposed components |
| The Forgotten | Ch. 3 | Intermittently disappears from the active timeline |
| Continuity Drone | Ch. 4 | Mobile robot that responds to temporal ability use |
| Paradox Hunter | Ch. 5 | Follows the player between eras |
| The Unwritten | Ch. 7 | Exists across two realities; requires combined powers |

Not all enemies require combat. Evasion, distraction and clever platforming are valid approaches. Give attacks readable anticipation and recovery windows. Bosses should evaluate learned mechanics, not just damage output.

## 9. Exploration, locked content and map

![Conceptual world map](assets/map.svg)

| Early discovery | Requirement | Reward |
|---|---|---|
| Malfunctioning clock | Moment Freeze | Hidden maintenance room |
| Destroyed railway bridge | Era Shift | Abandoned district |
| Two-person security gate | Time Echo | Secret recording |
| Collapsed elevator | Local Reversal | Underground facility |
| Translucent doorway | Phase Dash | Optional challenge room |
| Strange ancient seed | Causal Manipulation for advanced route | New exploration path |
| Incomplete floating staircase | Dual Reality | True-ending evidence |

A translucent doorway seen at Level 2 may become accessible only at Level 19. Let players mark it on the map. The map expands as places are discovered, with unknown routes indicated but major story secrets concealed. Add shortcuts to prevent long, repetitive backtracking. Fast travel opens in Chapter 4.

## 10. Central hub: The Station Between Seconds

![Hub evolution](assets/hub.svg)

The hub begins as a small abandoned railway carriage. Over time, it becomes a station outside normal time, populated by rescued characters and expanded facilities. It provides breathing room after demanding levels.

| Facility | Unlock |
|---|---|
| Mara's workshop | Chapter 2 |
| Historical archive | Chapter 3 |
| Ability training room | Chapter 3 |
| Fast-travel terminals | Chapter 4 |
| NPC living quarters | Chapter 4 |
| Equipment customization | Chapter 5 |
| Timeline investigation board | Chapter 6 |
| Erased world portals | Chapter 7 |

Rescued NPCs offer optional quests, conversations and occasional upgrades. The station visibly evolves, creating an emotional and mechanical sense of progress.

## 11. Collectibles and rewards

| Collectible | Purpose |
|---|---|
| Temporal Shards | Ability upgrades |
| Memory Fragments | Reveal missing character histories |
| Blueprint Pages | Equipment modifications |
| Forgotten Letters | Quests and secret locations |
| Historical Artifacts | Historical context and hub decorations |
| Paradox Keys | Late-game challenge rooms |
| Echo Drawings | Evidence for the true ending |

Rare items can be seen behind inaccessible obstacles before the required ability unlocks. Do not make the player collect everything for basic completion. Every collectible category should have a clear purpose when introduced.

## 12. Player engagement and pacing

![Challenge and capability curve](assets/pacing.svg)

| Interval | Target experience |
|---|---|
| 15–30 seconds | Interesting jump, interaction, enemy or discovery |
| 3–5 minutes | Puzzle variation, hidden route or encounter |
| 15–25 minutes | Level completion, reward, upgrade or character moment |
| 45–90 minutes | Major mechanic, boss, revelation or new region |
| Each chapter | Meaningful transformation of world and capabilities |

These are playtest targets, not artificial countdowns. Difficulty rises in waves: demonstrate a mechanic safely, let the player experiment, challenge mastery, then offer relief. Do not gate content by real-world waiting. The player should anticipate future content because the current gameplay is already enjoyable.

### First 60 minutes

| Minute | Experience |
|---|---|
| 0–5 | Wake up, meet Nora, explore apartment |
| 5–10 | Neighbourhood movement tutorial |
| 10–15 | Railway repair work |
| 15–20 | Discover sealed tunnel and device |
| 20–25 | Seven-second catastrophe |
| 25–35 | Escape through damaged tunnels |
| 35–40 | Discover district disappearance |
| 40–50 | Explore damaged infrastructure, basic enemies |
| 50–55 | Unlock and practice Moment Freeze |
| 55–60 | First temporal puzzle, evidence of Nora |

The opening should not explain the entire mythology or skill tree. The ordinary morning establishes emotional stakes, but keep the player in control and include meaningful movement immediately. Playtest the length of the opening; shorten it if players disengage before the incident.

## 13. User interface progression

![HUD evolution](assets/hud.svg)

- Beginning: health (when relevant) and contextual interaction prompts only.
- Chapter 2: era indicator, temporal energy/strain and currently unlocked powers.
- Chapter 4: more abilities and expanded health capacity.
- Late game: complete temporal interface, ideally context-sensitive rather than always displaying every icon.

Locked systems should not clutter the HUD. Reveal menus as they become useful. Allow remapping, readable text, distinct symbols in addition to colours, and reduced motion/flash options for time effects.

## 14. Death, checkpoints and difficulty

Temporal anchors preserve the last stable moment. On death, respawn near the failed challenge rather than repeating solved puzzles. Keep permanent story progress separate from temporary room state. Provide frequent autosaves, unlimited attempts, optional hints after repeated failures, separate combat/platforming difficulty, jump buffering and coyote time. Optional challenge rooms offer higher difficulty without blocking story completion.

## 15. Post-game

| Content | Purpose |
|---|---|
| Paradox Trials | Difficult combined-power platforming |
| Forgotten Histories | Optional erased-character stories |
| Alternate endings | Revisit decisions without replaying the entire campaign |
| New Game+ | Remixed encounters and selected earlier powers |
| Time Trials | Efficient movement and ability mastery |
| Secret areas | Finish exploring previously inaccessible places |
| Hidden encounter | Historical archive completion reward |

New Game+ should remix environments, not just inflate enemy health. Preserve sequence integrity when earlier powers are granted.

## 16. Development scope and implementation guidance

The full 32-level concept is a production target, not a requirement for the first release. The original first playable milestone is Chapters 1–2 (8 levels, two eras, roughly 2–2.5 hours). Before building those eight levels, prototype one short room that proves responsive movement, object freezing and era shifting are genuinely fun.

First playable systems: movement physics, wall jump, basic combat, Moment Freeze, Era Shift, checkpoints/save, dialogues, workshop/upgrades, one major boss and visible future gates.

| Risk | Recommended implementation boundary |
|---|---|
| Cross-era collision | Authored per-room era layers; validate target collision before shifting |
| Time Echo | Record fixed-tick movement/input and explicit interaction events; keep playback deterministic |
| Local Reversal | Bounded state history per eligible object; avoid rewinding the entire simulation |
| Historical changes | Authored event IDs and conditional room variants; no unrestricted history simulation |
| Dual Reality | Explicit compatible geometry layers and overlap rules |
| Save system | Versioned data: chapter, unlocked abilities, checkpoint, flags, collectibles and upgrades |

Use a data-driven ability registry with unlock prerequisites and configurable costs. Keep progression logic centralized, rather than hard-coding unlock rules across rooms. Build reusable interaction components and test each mechanic independently before adding combinations. Preserve engine neutrality; adapt the approach to the existing project rather than assuming an engine or language.

### Acceptance criteria for the first playable milestone

- The player can complete Levels 1–8 in order without acquiring later powers.
- Freeze and Shift each have a safe tutorial, practice room and combined challenge.
- At least one visible optional route becomes accessible after a later unlock.
- Checkpoints restore a valid room state; quitting and loading preserves permanent progress.
- All required jumps and puzzles are possible with mandatory abilities only.
- The first boss rewards understanding of the two available powers.
- The second chapter ends with the future-manufactured device revelation and a clear reason to continue.

## 17. The game's identity

| Chapter | Evolving relationship with time |
|---|---|
| 1 | Time happens around you. |
| 2 | Time becomes a place you can visit. |
| 3 | Time becomes something you can cooperate with. |
| 4 | Time becomes something you can reverse. |
| 5 | Time becomes something you can escape. |
| 6 | Time becomes something you can change. |
| 7 | Time becomes something you can combine. |
| 8 | Time becomes something whose future you decide. |

A player returning to the first railway station after Chapter 7 should feel like a different person. The location may not have changed, but the player's understanding of what is possible has.

## 18. Asset and design notes

All referenced SVGs are original schematic illustrations and concept placeholders included in the `assets/` directory. They are static equivalents of the earlier interactive visualizations and newly drawn environment concepts, not the exact external mood-board photographs or finished game art. The prior response reported that the reference repository returned a 404; this design is independent of that repository. Chapter 5–8 level titles, technical guidance and a few consistency rules are additional design decisions for this consolidated document. Durations, numbers, mechanics and art direction are provisional and require playtesting. Chapter estimates total approximately 12.5 hours before optional content. Keep the Markdown file and assets directory together to render all illustrations offline.
