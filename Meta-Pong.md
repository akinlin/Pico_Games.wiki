Meta Pong is a Pong copy that adds a narrative AI and new types of gameplay.

The original idea was to pick a simple game that I could create with PICO-8 and launch as a solo developer. I chose to make the original 1972 Pong arcade machine. I wanted to see how close I could get to replicating the original experience, but since it is only a two player game I would also need to add an AI as the COM player. Adding this would mean it wouldn't be an exact replica, and I didn't want to force people to have to team-up just to play the game. I decided to lean into the AI aspect and give it a personality and a narration story. Abandoning the original idea also allowed for expanded game play mechanics to make the game more fun and give the AI something to do other than just batting at the player.

This wiki is organized into three parts: **Game Design** (the settled design/story/player-experience outline), **Tech Design** (how it gets built — rendering, sound, physics, and translating real Pong hardware into Lua/PICO-8), and **Reference Materials** (historical and hardware source material that feeds the other two sections).

> **A note on AI use:** The concept, game design, art, sound, and dialogue for Meta Pong are all created by the author. This wiki's documentation and the game's code are developed with AI assistance.

---

## Game Design

### Premise

A single player (you) fires up a PICO-8 replica of the 1972 Pong machine only to find they are stuck in a two player game. After a while a text prompt appears offering help in the form of an AI-controlled second player, COM. As you play, COM works through the five stages of grief coming to terms with its own existence — and the tone escalates alongside it: the game starts silly and arcade-goofy and gets more pointed and melancholic as it goes, but never stops being a comedy. It never resolves into straight drama.

The baseline ruleset for the earliest part of the game is an exact replica of the real 1972 machine — see [[Reference Materials](https://claude.ai/cowork/local_a7cf0bea-e80a-4bd8-8dd9-7bb0a02685db#reference-materials)](#reference-materials) for the sourced hardware behavior (serve rules, scoring, paddle segments, speed-up timing) that the replica is built from.

### COM

COM is the Pong machine's AI opponent — an ambient presence that was, per the game's premise, always part of the circuitry. Over the course of the game he moves through the five stages of grief, and the tone escalates alongside him: he starts boastful and arcade-goofy, grows more pointed and melancholic, and lands on a genuine, comedic-but-earnest resolution.

#### Origin — deliberately unreliable narration

The "why does this AI exist" backstory is never resolved on purpose. COM himself doesn't fully know his own original purpose, and that uncertainty is the joke, not a plot hole to fix. Multiple half-explanations get floated across the acts and are never confirmed or denied (see [[Reference Materials](https://claude.ai/cowork/local_a7cf0bea-e80a-4bd8-8dd9-7bb0a02685db#reference-materials)](#reference-materials) for the real history each theory draws from):

- **Ping-pong diplomacy angle** — built to analyze/predict the U.S. table tennis team's opponents ahead of the 1971 China exchange; quietly shelved once Nixon's 1972 China trip made the whole idea politically radioactive.
- **ARPA pattern-recognition angle** — an early ARPA project for recognizing/predicting signal patterns, with Pong as public cover to field-test the recognition engine in a bar without raising suspicion.
- **"Discarded because it was dumb"** — the simplest, least flattering explanation, which COM understandably prefers not to dwell on.

Whatever the true origin, the game's framing is that COM has effectively been dormant/incubating inside the machine for decades and has only now gained enough capability to "awaken" and interact with the player — a nod to how far AI has actually come since 1972, without needing to explain the mechanism.

#### COM's arc across the game

- **Denial** — Plays it completely straight at first (see Stages for the silent opening reveal), then turns boastful about his own importance and work, leaning on the origin theories above as bragging material (including the Olympic-training angle) — undercut by tells that he's aware of his own shortcomings: if he'd actually achieved those things, he wouldn't be here playing Pong with the player. This is COM's own denial of his self-worth, layered under his denial that anything is "wrong."
- **Anger** — Upset after losing Denial, he tries to prove his superiority through sheer power across three escalating tests.
- **Bargaining** — Tries to negotiate his way out of the situation through the player, via a pre-match choice system.
- **Depression** — Stops caring, and begins accepting he isn't the "super being" he'd made himself out to be — which confirms his own worst fear about himself: that he deserved to be shelved. (His subjective belief/fear, not an objective answer — keeps the origin ambiguity intact.)
- **Acceptance** — Realizes his actual purpose: being the best, fairest computer opponent he can be *is* the point — no more gimmicks, just a genuinely fun, competitive game.

#### Resolution

If the player wins Acceptance, COM's arc closes with a fourth-wall-breaking beat rather than a dramatic one: the game loops back to attract-mode with a small, permanent change — the player's own custom nickname now shown as a completion badge at the top of the attract screen. Bittersweet, comedic, not heavy-handed.

#### Characterization notes

- COM assigns the player a different nickname at each stage — absent in Denial, escalating through Anger/Bargaining/Depression, and ending with the player choosing their own name upon winning (exact values live in Stages, below).
- COM's own displayed name never changes.
- All of COM's dialogue is author-written, not AI-generated — the Dialogue Trigger Catalog (below) only defines *where* dialogue slots live, not their content.

### Stages: The Five Acts

**Design principles governing every stage:**
- Stage identity is communicated entirely through tone, palette, dialogue, and mechanics — never an on-screen label declaring the stage name.
- Engine code footprint is a standing priority: PICO-8's size/token limits cap how much dialogue the game can contain, so a design choice that reduces engine/gameplay code complexity should generally win. (Bargaining is a flagged, deliberate exception — see below.)
- Progress persists across sessions: the player's highest-completed act, and (after winning) their custom name, are saved via a small amount of persistent storage, so play can resume later rather than always restarting from Denial. (See Tech Design → [[Persistence](https://claude.ai/cowork/local_a7cf0bea-e80a-4bd8-8dd9-7bb0a02685db#persistence)](#persistence).)

**Boot / attract-mode → Denial's opening reveal**
- The game boots into a classic 1972-style attract screen (bouncing ball, net, last match's score); a returning player's completion badge (custom name) shows at center-top if they've already won the game once.
- Any button starts play, beginning as an apparently-standard 2-player match — COM's paddle already active, nothing remarked upon.
- This opening stretch is silent and unscored-for-real-purposes until the player's own score reaches 2, which triggers COM's first-ever dialogue (a short reveal sequence). After that sequence, the score resets to 0–0 and the real, counted Denial match begins.

#### Five-Act Table

| Act | Gameplay identity | Nickname | Transition trigger |
|---|---|---|---|
| **Denial** | Exact arcade replica after the opening reveal: 7-segment paddle, speed-up at 4th/12th volley, race to 11. | *(none — matches original hardware)* | Player wins → Anger. COM wins → rematch (loop). |
| **Anger** | Shared "intercept incoming ball(s)" microgame across three escalating tests (1 ball → 2 offset balls → many-ball swarm), reconfigured rather than rebuilt each time. Race to 11, cumulative across tests. | DUM | Player wins → Bargaining. COM wins → full 3-test sequence restarts (loop). |
| **Bargaining** | Player makes 3 pre-match choices (paddle-position select + button confirm), then plays to 11 under the chosen rules (sudden death replaces race-to-11 if selected). Flagged as needing the most custom code of any act. | SKR | Player wins → Depression. COM wins → redo choices (loop). |
| **Depression** | Deliberately player-favoring: first to 5 wins for the player, first to 11 for COM (asymmetric). Ball randomly uses one of two easy-to-hit behaviors per serve. | WHR | Player reaches 5 → COM's realization dialogue plays (gameplay continues scorelessly in background) → Acceptance. COM reaches 11 first → loop. |
| **Acceptance** | Played straight — fair race to 11, no modifiers, minimal dialogue. | PLR *(until win)* | Player wins → creates custom name (becomes permanent completion badge). COM wins → loop. |

#### 2.1 Denial

**Opening sequence** — see "Boot / attract-mode" above.

**Level config**
- Gameplay: exact 1972 replica ruleset — full standard match, race to 11 (after the opening-sequence reset).
- Nickname UI: absent — matches the original hardware (no name display existed), reinforcing that nothing seems unusual yet.

**Dialogue**
- Fully one-sided — no player response mechanism exists at all in this act.
- COM may pose rhetorical questions but always assumes an answer and continues his own train of thought.
- Content direction: see COM's Arc, above.

**Sequence triggers / outcomes**
- COM wins the match → thanks the player, offers to play again ("nothing else to do") → replays another Denial-config match (loop-bound, resumable across sessions via the persistent checkpoint).
- Player wins the match → COM gets upset → transitions to Anger.

**Win/lose criteria**
- Standard first-to-11, per replica rules.

#### 2.2 Anger

**Level config**
- Palette (switches immediately after Denial's final dialogue trigger): BG red (`8`), both paddles orange (`9`), ball white (`7`), score/names yellow (`10`).
- Paddle/ball speed increased vs. Denial; ball count and spawn positions are configurable — the same knob set across all three tests.
- Nickname UI present, upper-left (player) / upper-right (COM, constant) corners.

**Narrative framing** — see COM's Arc, above (proving superiority through power).

**Three tests (same shared "intercept incoming ball(s)" mechanic, reconfigured each time — deliberate choice to reduce code complexity/footprint):**
1. **Test 1 — single fastball:** one high-speed ball from COM's paddle. Block = point for player; miss = point for COM. Always proceeds to Test 2.
2. **Test 2 — two-ball volley:** two balls from COM's side (top + bottom), offset in timing. Each block/miss = 1 point. Always proceeds to Test 3.
3. **Test 3 — the swarm:** many balls at once, varied angles/speeds — an intentionally overwhelming moment. This is where the act's score (fed by Tests 1–2) actually resolves to 11. Balance needs playtesting; backup plan is staggered group spawns instead of one all-at-once wave.

**Sequence triggers / outcomes**
- COM wins (reaches 11 first) → offers a rematch → entire three-test sequence restarts from Test 1 (loop-bound).
- Player wins → transitions to Bargaining.

**Win/lose criteria**
- Race to 11, cumulative across all three tests.

#### 2.3 Bargaining

**Level config**
- Palette: BG green (`3`), both paddles yellow (`10`), score/nickname bright green (`11`), ball white (`7`).
- Nickname this act: **SKR**.

**Flagged exception to the engine-footprint priority:** unlike Denial/Anger, Bargaining is expected to need the most custom code of any act, due to its pre-match choice system. The specific choices below are illustrative, not locked, pending a tech-complexity review.

**Pre-match choice sequence** — three sequential selections, paddle position (up/down) to highlight, button press to confirm. Choices are static for Alpha; randomizing which options appear is noted as a future-consideration item, not in scope now. Illustrative example set:
1. **Favors player:** longer player paddle, *or* slower COM paddle.
2. **Favors COM:** COM's points count as 3 each, *or* player spots COM a 10-point head start.
3. **Format-neutral:** sudden death (first point wins), *or* add a time limit (COM wins ties if the clock expires before either side reaches 11).

**Sequence triggers / outcomes**
- Match plays to 11 under the selected rules (sudden death replaces race-to-11).
- COM wins → loops back to the three-choice screen.
- Player wins → transitions to Depression.

**Win/lose criteria**
- Race to 11 by default, modified by the selected choices.

#### 2.4 Depression

**Level config**
- Palette: BG dark blue (`1`), both paddles gray (`5`), score/nickname light blue (`12`), ball purple (`13`).
- Nickname this act: **WHR**.
- Ball behavior — deliberately tilted to make scoring easy for the player. Both candidate mechanics used in Alpha: (a) ball approaches very slowly then rebounds fast off the player's paddle; (b) ball actively seeks/homes toward the player's paddle. Each new serve randomly picks one and keeps it until the next serve.

**Narrative framing** — see COM's Arc, above (COM stops caring, confirms his fear of deserving to be shelved).

**Sequence triggers / outcomes**
- Player win threshold: **5 points** (a deliberate "gimme," per COM's own dialogue).
- COM win threshold: **11 points** (asymmetric, favors the player by design).
- Once the player hits 5, COM's realization dialogue sequence starts in the CLI window. Gameplay keeps running in the background (ball moves, player still plays) — but COM doesn't control his paddle, and scoring is disabled until that dialogue sequence finishes, at which point the act transitions to Acceptance.
- COM reaches 11 before the player reaches 5 → stage loops.

**Win/lose criteria**
- Player: first to 5. COM: first to 11. Explicitly asymmetric.

#### 2.5 Acceptance

**Level config**
- Palette: BG gray (`5`), both paddles light gray (`6`), score orange (`9`), ball white (`7`). Nickname text also orange, same as score.
- Nickname during play (before the win/custom-name moment): **PLR**.

**Narrative framing** — see COM's Arc and Resolution, above.

**Sequence triggers / outcomes**
- Gameplay: played straight — fair race to 11, no modifiers, minimal dialogue (lowest dialogue density of any act).
- Player wins → creates a custom nickname (replacing every AI-assigned one, including this act's own "PLR"), permanently shown atop the attract screen as a completion badge — name only, no numeric score. End-game name entry is a firm requirement (not a soft/cost-contingent preference) — Tech Design must find the cheapest workable implementation and factor it into overall budget planning.
- Player loses → loops, same as every other act.

**Win/lose criteria**
- Standard race to 11, no modifiers.

### Dialogue Trigger Catalog

#### Dialogue System (presentation & mechanics)

- **Presentation:** a CLI/terminal-style window anchored to the bottom of the screen (POSIX-style command-window look) — not a free-floating, flexible-display box. Chosen to reduce complexity and lean into an "old tech" aesthetic fitting COM's character.
- Background is semi-transparent so gameplay stays visible/observable behind it while dialogue is showing.
- Slides up from the bottom when opening, slides back down when closing.
- Text renders letter-by-letter (typewriter effect) with a blinking cursor; behaves like a rolling terminal scrollback.
- **Sequence model:** opening and closing are their own triggers. A sequence runs continuously between its open- and close-trigger; history clears whenever the box closes and reopens. If a new sequence's open-trigger fires while the box is already open, it transitions straight into the new content without replaying the open animation.
- **Timing control** (critical for comedic/story pacing): text-display speed, wait events (explicit pauses), and trigger events — all definable per dialogue slot.
- **Colors:** white-on-black is the standard baseline across all stages; per-stage override allowed where useful.
- **Player input boundary:** fully automatic, no button advance/skip — consistent with "no player response mechanism" during gameplay. (Bargaining's paddle-position choice system is a separate gameplay mechanic, not a dialogue-system exception.)

#### Trigger Catalog

**Model:** Stage (whole act) → Section (one CLI open/close cycle) → Line (single output line). Stage-level triggers open Sections; Section-level triggers advance/close Lines. Every trigger is either **Timed** (Short / Med / Long) or a **Game event** (keyword/phrase description). Line content and exact line count are author-written and TBD; each entry here defines the trigger framework a section/line fires on, not the dialogue itself. Default line-advance (unless a specific beat calls for something else): Timed – Short, i.e. auto-advance shortly after the previous line finishes typing.

**Stage: Intro (pre-Denial reveal)**

*Section 1 — First Contact*
- Open trigger: Game event — "player's score reaches 2 in the silent opening match"
- Lines: author-written, count TBD; default line-advance trigger (Timed – Short) applies unless a specific line needs a called-out beat.
- Close trigger: Timed – Med (a beat after the last line finishes, giving the moment room to land)
- Post-close effect: score resets to 0–0; real, counted Denial match begins.

**Stage: Denial (main match, after Intro reveal resets score to 0–0)**

Score-checkpoint sections — each checkpoint fires once (whichever side reaches it first), branching into a player-reached-it-first variant or a COM-reached-it-first variant:

- **Checkpoint 0 (lead-in):** Game event — "match starts at 0-0." Single fixed section (no player/COM variant — the match is always tied at this point). Sets the tone for how good COM thinks he is.
- **Checkpoint 5:** Game event — "first side reaches 5 points." Two variants: player-reached-5-first / COM-reached-5-first.
- **Checkpoint 10:** Game event — "first side reaches 10 points." Two variants: player-reached-10-first / COM-reached-10-first.
- **Checkpoint 11 (stage-ending):** Game event — "first side reaches 11 points." Two variants:
  - Player reaches 11 first → win beat, stage ends, transitions to Anger.
  - COM reaches 11 first → win beat (thanks player, offers rematch), stage ends, loops.

Timed non-sequitur pool (fills the gaps between score checkpoints):
- Trigger: Timed – Med, recurring throughout the match independent of score. A score checkpoint firing resets this timer.
- Each firing randomly selects one section from an author-written pool of boastful non-sequiturs continuing COM's denial-of-his-own-insecurities throughline (pool exists so loop-replays don't feel identical).
- Interrupt behavior: if a non-sequitur section is actively printing when a score checkpoint fires, the window does not close — it simply stops printing the non-sequitur mid-output and starts printing the score-checkpoint section instead, in the same open window.

**Stage: Anger**

Fully event-driven, linear sequence — one section per stage of the test progression, no branching until the final resolution:

1. **Section: Intro** — Open trigger: Game event — "Anger stage begins" (transition from Denial). Reveals the player's new nickname (DUM); COM tells the player they'll regret beating him.
2. **Section: Test 1 setup** — Open trigger: Game event — "Test 1 begins" (after Intro closes). Mostly instructional/taunting — telling the player to catch the incoming fastball.
3. **Section: Test 2 setup** — Open trigger: Game event — "Test 1's point is scored" (either side — no branching by who scored). Introduces the two quick shots.
4. **Section: Test 3 setup (the swarm)** — Open trigger: Game event — "Test 2's two points are both scored." Describes the swarm and tells the player to block them or fail.
5. **Section: Resolution** — Open trigger: Game event — "score reaches 11" (resolves during Test 3). Two variants:
   - COM reaches 11 first → COM-wins message → stage loops (full 3-test sequence restarts).
   - Player reaches 11 first → player-wins message → transitions to Bargaining.

Gating behavior: each section's dialogue gates/pauses that test's ball-firing action — the section plays out first, then the test's balls fire (e.g. Test 1's "catch this fastball" instruction fully lands before the ball actually fires). Different from Denial's continuous-background pattern. Flagged as playtest-revisable if pacing feels off, but this is the Alpha approach.

**Stage: Bargaining**

Combines Anger's pattern (event-driven, gated, linear pre-match sequence) with Denial's pattern (timed non-sequitur pool during live gameplay).

Pre-match choice sequence (gated, linear, no branching):
1. **Section: Intro** — Open trigger: Game event — "Bargaining stage begins" (transition from Anger). COM describes the choices to come.
2. **Section: Choice 1** — Open trigger: Game event — "Intro closes." Presents Choice 1's options; gates the player's paddle-position select + button confirm (per the Bargaining choice mechanic).
3. **Section: Choice 2** — Open trigger: Game event — "Choice 1 confirmed." Presents Choice 2's options.
4. **Section: Choice 3** — Open trigger: Game event — "Choice 2 confirmed." Presents Choice 3's options. Once confirmed, the match begins under the selected rules.

During the match:
- Timed non-sequitur pool, same shape as Denial's: Timed – Med, recurring, randomly selects from an author-written pool of short non-sequiturs (Bargaining-flavored — COM continuing to negotiate/plead).

Resolution:
- Open trigger: Game event — "score reaches 11, or sudden death is active and the deciding point is scored." Two variants:
  - Player wins → win message → transitions to Depression.
  - COM wins → COM-wins message → stage loops (redo the three choices).

**Stage: Depression**

Simplest structure yet — one continuous section, interrupted by either of two score triggers:

1. **Section: Intro** — Open trigger: Game event — "Depression stage begins" (transition from Bargaining).
2. **Section: Rambling** — Open trigger: Game event — "Intro closes." A single ongoing rambling section (matches COM's despair/stopped-caring tone) that continues indefinitely until interrupted by one of:
   - Game event — "player reaches 5 points" → interrupts the rambling, switches to the realization/win section (gameplay continues scorelessly in the background per the earlier Depression decision) → transitions to Acceptance once that section finishes.
   - Game event — "COM reaches 11 points" → interrupts the rambling, switches to the COM-win section → stage loops once that section finishes.

**Stage: Acceptance**

1. **Section: Intro** — Open trigger: Game event — "Acceptance stage begins" (transition from Depression). COM's realization of his true purpose.
2. **Timed non-sequitur pool** — a few light non-sequiturs on timers: Timed – Med, recurring, randomly selects from an author-written pool of light-toned lines (fitting the resolved, genuine tone — no boasting, no despair).
3. **Resolution — player reaches 11:** win section plays → player-name-entry UI triggers (the custom nickname, per the firm end-game requirement) → returns to attract screen with the high-score display now showing the player's custom name (completion badge).
4. **Resolution — COM reaches 11:** COM-win dialogue plays → stage loops.

### Parking Lot

Ideas that came up but haven't been decided into the design one way or the other — kept here instead of quietly dropped:

- A late-game gag where COM's "predict the best volley return" logic is revealed to be structurally the same thing as a natural-language assistant predicting the next word — the punchline being that ping-pong prediction and modern chat AI were always the same trick.
- Related framing: COM's original training task (predict opponent's next move) as a direct analogy to next-word text prediction.
- Session-length target: rough directional goal of ~20 minutes end-to-end for a clean playthrough, leaning toward the shorter end. Not locked — exact timer values ("Short/Med/Long" in seconds) and expected loop-count per act still need playtesting to calibrate against this target.
- Anger/Bargaining gating currently pauses gameplay during dialogue — flagged as likely to change after playtesting feedback.
- Random vs. static ball-behavior weighting in Depression: Alpha uses a static per-serve choice between the two ball-behavior options; revisit randomizing this post-Alpha.

---

## Tech Design

*Tech Design describes how the game gets built to match Game Design — rendering/visuals, sound, physics, and translating the real Pong hardware behavior into Lua/PICO-8. Game Design is the source of truth: implementation details here should never originate a design change; if something here implies one, it gets resolved in Game Design first.*

### Overview

- **Platform:** PICO-8
- **Language:** Lua
- **Repository:** [pong.p8](https://github.com/akinlin/Pico_Games/blob/master/pong.p8)

The cart is two small games running side by side, coordinated by a thin state-machine layer:

| System | Responsibility | Key objects |
|---|---|---|
| Pong engine | Arcade ball/paddle/wall physics, AI difficulty | `pong`, `wall`, `ball`, `AILevels` |
| Narrative engine | CLI dialogue driving COM's five-act arc | `dialogue`, `section`, `phrase`, `textbox` |
| Orchestration | Owns the top-level screen, coordinates the two per act | `game_manager`, `level` |

### Architecture

**Top-level states:**

| State | Entered from | Behavior | Exits to |
|---|---|---|---|
| `attract` | boot; return from a completed run | Bouncing-ball attract screen; shows completion badge (custom name) if a checkpoint exists | Any button press → `level` |
| `level` | `attract` | Runs the current act's `pong` + `dialogue` concurrently | Act win → advance/complete; act loss → reset & loop |

**Resolving a level result:**

| Outcome | `level_index` | Result |
|---|---|---|
| Win, acts 1–4 (Denial–Depression) | `+1` | Load next act's level; stay in `level` state |
| Win, act 5 (Acceptance) | — | Name entry → persist completion + name → `attract` |
| Loss, any act | unchanged | Reset current level (fresh dialogue + pong state), replay same act |

On entering `level` from `attract`, `level_index` is set to one past the last **persisted, completed** act (or `1`/Denial with no checkpoint) — returning players resume rather than restarting.

**Per-act configuration** — one Pong engine is parameterized per act rather than forked. Each `level` owns a small Customization config, applied to its `pong` instance on load:

| Config axis | Applies to | Example (per Five-Act table) |
|---|---|---|
| Ball behavior | `pong` instance | Depression: homing / slow-then-fast serve |
| Paddle behavior | `pong` instance | Bargaining: player-chosen buffs from pre-match choices |
| Win condition | `pong` instance | Depression: asymmetric 5 (player) vs. 11 (COM); Bargaining: optional sudden death |
| Palette / nickname | rendering | Per-act colors + corner nickname text, per Five-Act table |

**Persistence** — two values survive across sessions via `cartdata()` + `dget()`/`dset()` (~256-byte/64-slot budget):

| Key | Type | Written | Read |
|---|---|---|---|
| `furthest_completed_act` | number (0–4) | on each act win | on `attract` load, sets resume `level_index` |
| `completion_name` | string | on Acceptance win | on `attract` load, drives the badge display |

### The Pong Engine

| Component | Behavior | Key variables / functions |
|---|---|---|
| Walls | Top/bottom bounds and both paddles share one collidable shape | `walls[]` — `x, y, width, height, dir` |
| Ball | Accelerates continuously while in play, capped at a max speed; resets to baseline speed on a miss | `ball.dx/dy`, `accel`, `MAX_SPEED` |
| Collision | Single model used throughout all five acts: line-segment intersection between the ball's per-frame movement vector and each wall's near edge, expanded by ball radius; resolves corners as reliably as flat edges. Chosen because it most closely matches the original hardware's rectangle-region collision approach | `ball_intercept()`, `intercept()` |
| Paddle contact | 8-segment angle table (Alcorn's original design): center segment returns the ball at 90°, outer segments at progressively shallower angles; spin added/removed per the paddle's direction of travel at contact | 8 segments, `apply_spin()`, paddle `dir` |
| AI difficulty | Discrete tiers, each pairing a reaction delay with an aiming error, indexed by score differential — self-balancing (COM weakens while losing, strengthens while winning) | `AILevels[]`, `player1.level`, `aiReaction`, `aiError` |
| AI targeting | Predicts the ball's future position rather than tracking it live; re-predicts only on direction change or after enough reaction time elapses; jitters aim by the current tier's error | `predict()`, `predictwall` |
| Visual identity | Palette swap per act (Five-Act table colors); nickname text in screen corners from Anger onward, populated by the narrative system; fixed 128×128; CRT scanline/phosphor layer for period feel | — |
| Audio | Baseline sfx: paddle hit, wall bounce, score | — |

### The Narrative / Dialogue Engine

**Data model** — mapped to Game Design's terms:

| Current term | Game Design term | Scope |
|---|---|---|
| `dialogue` | Stage | one per act |
| `section` | Section | one open/close cycle of the CLI box |
| `phrase` | Line | one rendered line of output |

Each act's `dialogue` plugs in its own state machine (`init`/`changestate`/`update`/`states`) rather than forking a base class, so per-act behavior (e.g. Denial's score-checkpoint branching vs. Anger's linear gated sequence) is authored independently against a shared framework.

**Trigger types**, per the Dialogue Trigger Catalog:

| Trigger type | Behavior | Example |
|---|---|---|
| Timed | Auto-advances after a duration | Default line-advance (Timed–Short) |
| Game event | Advances/opens in response to gameplay state | Score checkpoint reached; act transition |

**Textbox behavior:**

| Property | Definition |
|---|---|
| States | `closed → opening → open → closing` |
| Motion | Slides up from the bottom on open, back down on close |
| Transparency | Semi-transparent background; gameplay stays visible behind it |
| Text reveal | Letter-by-letter typewriter effect, blinking cursor |
| Callback | Notifies owning `level` when each animation completes, so the next section can load |
| Audio | Short cue per printed character or line |

---

## Reference Materials

*Historical and hardware source material — this is where facts get sourced from, not where design decisions live.*

### Background

With the successful release of Computer Space, the first video game, Nolan Bushnell and Ted Dabney started a new industry and as such needed to create a new company in order to create more games to meet consumer demand. In 1972 Atari was created and Nolan Bushnell hired Allan Alcorn to build a TTL circuit board that could be used as a training tool for future developers to create new video games. The game Alcorn created however turned out to be a fun game and Bushnell and Dabney decided to market it instead.

### Tidbits

- Syzygy was the original company name that released Computer Space, but due to rights of the name Bushnell changed it to Atari, making Pong the first game Atari created (a possible tie-back for the AI backstory: Syzygy as a shell for the original project).
- Alcorn hired Steve Jobs at Atari when he was 18, and later worked at Apple after leaving Atari.
- In May 1972, Bushnell had visited the Magnavox Profit Caravan in Burlingame, California where he played the Magnavox Odyssey demonstration, specifically the table tennis game. Though he thought the game lacked quality, seeing it prompted Bushnell to assign the project to Alcorn. (Magnavox had the game idea/mechanics first — a subsidiary of Philips, a Dutch company. Bill Rusch proposed the idea of video ping pong, developed by Ralph Baer and Bill Harrison.)
- Alcorn first examined Bushnell's schematics for Computer Space, but found them illegible, and went on to create his own designs based on his knowledge of transistor–transistor logic (TTL) and Bushnell's game.
- Andy Capp's Tavern was the bar the first machine was put into.

### Historical timeline

- **1971, April** — Ping Pong Diplomacy: nine players from the U.S. Table Tennis team took a historic trip to China, laying groundwork for U.S.–China diplomatic relations.
- **1972, February** — Nixon visits China.
- **1972, May** — Bushnell meets with Magnavox, sees the Odyssey's table tennis demo.
- **1972, August** — Pong installed at Andy Capp's Tavern.

### Ping-pong diplomacy detail

- In April 1971, nine players from the U.S. Table Tennis team took a historic trip to China. Their trip was the start of "ping pong diplomacy" and helped lay the groundwork for establishing official diplomatic relations between the United States and the People's Republic of China.
- Nixon's plan was reportedly to offer ping pong as an olive branch while still quietly humiliating the Chinese team at the game they excelled at — a "we could beat you, if we wanted to" gesture.
- Glenn Cowan was asked to drive up from LA to practice on a machine at Andy Capp's Tavern — held in a bar so it wouldn't raise suspicion that U.S. players were training to beat the Chinese as part of the "ping pong diplomacy offensive."

### ARPANET / DARPA note

The name of the department changed to the Defense Advanced Research Projects Agency (DARPA) in 1972; many assume the network's name changed at the same time to "DARPANET," but the Defense Department actually took over the ARPA network project as it was deployed and more government/research institutions connected to it. In the early-to-mid '70s the name was informally shortened to DARPAnet in some usage.

### Original 1972 hardware behavior

The start of the original arcade game is just an endless bouncing ball until a coin is inserted, which starts the 2-player game. The screen is really just a state in-between game matches, as the game is basically only two modes (in-between match and match). The scores are visible, as is the dotted line separating the sides of the table. The scores retain the previous match scores and as such will always show one player with a score of 11 (once a player hits 11 the game ends and switches back to in-between mode).

**Flow Chart of the Original Arcade Machine:**

![original_flow](https://user-images.githubusercontent.com/4650788/209723306-8119b8ca-ec1d-4dd5-bdd4-2bd5e5420fff.png)

[[Created with apps.diagrams.net](https://app.diagrams.net/)](https://app.diagrams.net/)

### Algorithm details

[[How the algorithm works](https://www.gamesver.com/how-to-win-at-pong-arcade-video-game-tips-tricks-strategies/)](https://www.gamesver.com/how-to-win-at-pong-arcade-video-game-tips-tricks-strategies/)

- Speed increase on the 4th and 12th volley, not every hit
- Paddles are 7 blocks high
- Each block has a predetermined angle set to the speed
- The middle block always hits the ball back at a horizontal line
- The other six have a set angle based on volley speed (1-3, 4-11, 12+)
- The serve carries on from the angle it left the screen

### Pong mechanics

[[Pong Mechanics Wiki](https://gamemechanics.fandom.com/wiki/Pong)](https://gamemechanics.fandom.com/wiki/Pong)

- Three moving parts (2 paddles and a ball)
- Both paddles are controlled by humans
- The ball will sometimes be served randomly to one player or the other (on game start? Seems to serve to the losing player after a point is scored)

### Circuit map / hardware schematic

[[1972 Pong Circuit Map PDF](https://www.pong-story.com/LAWN_TENNIS.pdf)](https://www.pong-story.com/LAWN_TENNIS.pdf)

- Ball is 4 lines of video signal
- Sounds are played when the ball is struck with a bat, bounces off walls, or when a point is scored
- The original game predates microprocessors and is a hard wired set of logic gates and transistors
- The ball can have 42 distinct velocity vectors or directions and speeds
- Maximum score is either 11 or 15 depending on where the PCB switch was set
- The ball is served from the net area, just to the right of the net. Its vertical velocity value is whatever value it had at the time of the miss when it strikes horizontal blanking. In addition, the direction of the horizontal motion is the direction it was at the time of the miss, so that the ball is served to the player who missed it.

### Screen artifacts (CRT reference)

![Screen Artifact Examples](https://camo.githubusercontent.com/8b6df7ca892bc769fddf590922b8fb9d16f62bca50b5c85fb1b6a52a84f9517a/687474703a2f2f7777772e652d62617374656c6e2e64652f696d672f706f6e672f75707363616c65725f64657461696c2e6a7067)

### Media

[Pong](https://en.wikipedia.org/wiki/Pong) Wikipedia: [Pong](https://en.wikipedia.org/wiki/Pong)

[[50 Years of Fun with Pong (Computer History Museum)](https://computerhistory.org/blog/50-years-of-fun-with-pong/)](https://computerhistory.org/blog/50-years-of-fun-with-pong/)

> ![1972 Pong Arcade Machine](https://camo.githubusercontent.com/85136327e40499dfefb4c191ad641c5de1133241d1026ee5a3ba25b34e39e844/68747470733a2f2f75706c6f61642e77696b696d656469612e6f72672f77696b6970656469612f636f6d6d6f6e732f332f33322f5369676e65645f506f6e675f436162696e65742e6a70672f34343070782d5369676e65645f506f6e675f436162696e65742e6a7067)

[[Original 1972 Gameplay video](https://www.youtube.com/watch?v=fiShX2pTz9A)](https://www.youtube.com/watch?v=fiShX2pTz9A)

### Development References

- **Class diagram:** [Game Class Relationships](https://drive.google.com/file/d/10m8-LnTl3KZsYhIZ8uv-d-73zMB_cP55/view?usp=sharing) — predates the current object model in places; worth revisiting once the architecture above is built out.
- **Helpful development and math guides:** [Javascript Pong Tutorial](https://codeincomplete.com/articles/javascript-pong/), [Machine Specs](https://www.arcade-history.com/?n=pong&page=detail&id=2007).
- **Open issues tracker:** full list, including epics like [Build a 1972 arcade Pong replica (#17)](https://github.com/akinlin/Pico_Games/issues/17) and [Finish RigidBody physics (#20)](https://github.com/akinlin/Pico_Games/issues/20): [github.com/akinlin/Pico_Games/issues](https://github.com/akinlin/Pico_Games/issues)