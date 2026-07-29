Meta Pong is a Pong copy that adds a narrative AI and new types of gameplay.

The original idea was to pick a simple game that I could create with PICO-8 and launch as a solo developer. I chose to make the original 1972 Pong arcade machine. I wanted to see how close I could get to replicating the original experience, but since it is only a two player game I would also need to add an AI as the COM player. Adding this would mean it wouldn't be an exact replica, and I didn't want to force people to have to team-up just to play the game. I decided to lean into the AI aspect and give it a personality and a narration story. Abandoning the original idea also allowed for expanded game play mechanics to make the game more fun and give the AI something to do other than just batting at the player.

This wiki is organized into three parts: **Game Design** (the settled design/story/player-experience outline), **Tech Design** (how it gets built — rendering, sound, physics, and translating real Pong hardware into Lua/PICO-8), and **Reference Materials** (historical and hardware source material that feeds the other two sections).

> **A note on AI use:** The concept, game design, art, sound, and dialogue for Meta Pong are all created by the author. This wiki's documentation and the game's code are developed with AI assistance.

---

## Game Design

### Premise

A single player (you) fires up a PICO-8 replica of the 1972 Pong machine only to find they are stuck in a two player game — with nobody in the other seat. The second paddle sits there, unmanned, while you score against an opponent that isn't playing. After a couple of points a text prompt appears, and the machine introduces itself: COM, an AI that was, per the game's premise, always inside the circuitry. It takes the empty paddle and asks you for a real game. As you play, COM works through the five stages of grief coming to terms with its own existence — and the tone escalates alongside it: the game starts silly and arcade-goofy and gets more pointed and melancholic as it goes, but never stops being a comedy. It never resolves into straight drama.

The baseline ruleset for the earliest part of the game is an exact replica of the real 1972 machine — see [Reference Materials](#reference-materials) for the sourced hardware behavior (serve rules, scoring, paddle zones, speed-up timing) that the replica is built from.

### COM

COM is the Pong machine's AI opponent — an ambient presence that was, per the game's premise, always part of the circuitry. Over the course of the game he moves through the five stages of grief, and the tone escalates alongside him: he starts boastful and arcade-goofy, grows more pointed and melancholic, and lands on a genuine, comedic-but-earnest resolution.

#### Origin — deliberately unreliable narration

The "why does this AI exist" backstory is never resolved on purpose. COM himself doesn't fully know his own original purpose, and that uncertainty is the joke, not a plot hole to fix. Multiple half-explanations get floated across the acts and are never confirmed or denied (see [Reference Materials](#reference-materials) for the real history each theory draws from):

- **Ping-pong diplomacy angle** — built to analyze/predict the U.S. table tennis team's opponents ahead of the 1971 China exchange; quietly shelved once Nixon's 1972 China trip made the whole idea politically radioactive. COM's version of this story has U.S. players quietly driving out to practice against the machine in a bar, chosen so nobody would wonder why the national team was training there. (The real timeline doesn't allow this — the first machine reached Andy Capp's Tavern sixteen months after the China trip. COM does not mention that.)
- **ARPA pattern-recognition angle** — an early ARPA project for recognizing/predicting signal patterns, with Pong as public cover to field-test the recognition engine in a bar without raising suspicion.
- **"Discarded because it was dumb"** — the simplest, least flattering explanation, which COM understandably prefers not to dwell on.

Whatever the true origin, the game's framing is that COM has effectively been dormant/incubating inside the machine for decades and has only now gained enough capability to "awaken" and interact with the player — a nod to how far AI has actually come since 1972, without needing to explain the mechanism.

#### COM's arc across the game

- **Denial** — Plays it completely straight at first (see Stages for the wordless opening reveal), then turns boastful about his own importance and work, leaning on the origin theories above as bragging material (including the national-team-training angle) — undercut by tells that he's aware of his own shortcomings: if he'd actually achieved those things, he wouldn't be here playing Pong with the player. This is COM's own denial of his self-worth, layered under his denial that anything is "wrong."
- **Anger** — Upset after losing Denial, he tries to prove his superiority through sheer power across three escalating tests.
- **Bargaining** — Tries to negotiate his way out of the situation through the player, via a pre-match choice system.
- **Depression** — Stops caring, and begins accepting he isn't the "super being" he'd made himself out to be — which confirms his own worst fear about himself: that he deserved to be shelved. (His subjective belief/fear, not an objective answer — keeps the origin ambiguity intact.)
- **Acceptance** — Realizes his actual purpose: being the best, fairest computer opponent he can be *is* the point — no more gimmicks, just a genuinely fun, competitive game.

#### Resolution

If the player wins Acceptance, COM's arc closes with a fourth-wall-breaking beat rather than a dramatic one: the game loops back to attract-mode with a small, permanent change — the player's own custom nickname now shown as a completion badge at the top of the attract screen. Bittersweet, comedic, not heavy-handed.

#### Characterization notes

- COM assigns the player a nickname in every act except Denial, where none is displayed: **DUM** in Anger, **SKR** in Bargaining, **WHR** in Depression, and **PLR** in Acceptance. Winning Acceptance replaces all of them with a name the player chooses.
- COM's own displayed name never changes.
- All of COM's dialogue is author-written, not AI-generated — the Dialogue Trigger Catalog (below) defines *where* dialogue slots live, not their content.

### Stages: The Five Acts

**Design principles governing every stage:**

- Stage identity is communicated entirely through tone, palette, dialogue, and mechanics — never an on-screen label declaring the stage name.
- Engine code footprint is a standing priority: the cart has a hard ceiling of **65,535 characters**, shared between engine code and every line COM speaks, so a design choice that reduces engine/gameplay complexity buys dialogue. (Bargaining is a deliberate exception — see below.)
- Progress persists across sessions: the player's highest-completed act, and (after winning) their custom name, are saved via a small amount of persistent storage, so play can resume later rather than always restarting from Denial. (See Tech Design → [Architecture](#architecture).)

#### How COM plays — fairness as a story mechanic

COM's AI difficulty is not one setting. Through Denial, Anger, Bargaining, and Depression, COM's skill **self-balances against the score** — he weakens as he pulls ahead and sharpens as he falls behind, quietly keeping the match close. In **Acceptance he stops doing this** and holds a single fixed skill level for the whole match.

This is the mechanical expression of COM's arc. Every act up to the ending has COM adjusting himself in response to the player; acceptance is the act where he stops. The player will likely never name it, but the ending plays fair in fact, not just in dialogue.

#### Player controls

The player's paddle is moved with the up/down buttons and **accelerates while held**, easing in from rest toward a maximum speed rather than snapping to full speed instantly.

This is a deliberate divergence from the original machine, which used an analog knob — absolute position, instantaneous, no inertia at all. Reproducing that faithfully on PICO-8 would require mouse input, which is unavailable on handhelds and flags a warning on the BBS. Momentum-based buttons give a closer *felt* approximation of a physical control than fixed-speed buttons do, and cost nothing in cart space that would otherwise go to dialogue. Acceleration curve and maximum speed are tuned in playtesting.

**Boot / attract-mode → Denial's opening reveal**

- The game boots into a classic 1972-style attract screen: the ball bounces freely off all four walls, the net is drawn, the previous match's score remains on screen (0–0 on a cold boot), the paddles are hidden, and all sound is muted. A returning player's completion badge shows at center-top if they have finished the game and entered a name.
- Any button starts play. The machine sets up what looks like a standard 2-player match — but **the second paddle is unmanned and never moves.** The player scores freely against an opponent that isn't there, and nothing acknowledges that this is unusual.
- This opening stretch has **no dialogue** (gameplay sound effects play as normal), and the points do not count toward anything. When the player's own score reaches **2**, COM makes contact for the first time over the CLI window.
- The conversation is entirely one-sided — no player response mechanism exists. **Partway through it COM takes control of the second paddle**, which simply starts moving mid-sentence, and he then tells the player they should play a real game.
- When the sequence closes, the score resets to 0–0 and the real, counted Denial match begins.

**Finishing the game.** Once a player has won Acceptance, the completion checkpoint records the game as finished. Pressing start from then on begins a fresh run at Denial, with the completion badge remaining on the attract screen permanently.

#### Five-Act Table

| Act | Gameplay identity | Nickname | Transition trigger |
|---|---|---|---|
| **Denial** | Exact arcade replica after the opening reveal: 8-zone paddle returning 7 distinct angles, three-tier speed-up at the 4th and 12th volley, race to 11. | *(none — matches original hardware)* | Player wins → Anger. COM wins → rematch (loop). |
| **Anger** | Shared "intercept incoming ball(s)" microgame across three escalating tests (1 ball → 2 offset balls → many-ball swarm), reconfigured rather than rebuilt each time. Race to 11, cumulative across tests. | DUM | Player wins → Bargaining. COM wins → full 3-test sequence restarts (loop). |
| **Bargaining** | Player makes 3 pre-match choices (paddle-position select + button confirm), then plays to 11 under the chosen rules (sudden death replaces race-to-11 if selected). Needs the most custom code of any act. | SKR | Player wins → Depression. COM wins → redo choices (loop). |
| **Depression** | Deliberately player-favoring: first to 5 wins for the player, first to 11 for COM (asymmetric). Ball randomly uses one of two easy-to-hit behaviors per serve. | WHR | Player reaches 5 → COM's realization dialogue plays (gameplay continues scorelessly in background) → Acceptance. COM reaches 11 first → loop. |
| **Acceptance** | Played straight — fair race to 11, no modifiers, COM at a fixed skill level, minimal dialogue. | PLR *(until win)* | Player wins → creates custom name (becomes permanent completion badge). COM wins → loop. |

#### Denial

**Opening sequence** — see "Boot / attract-mode" above.

**Level config**

- Gameplay: exact 1972 replica ruleset — full standard match, race to 11 (after the opening-sequence reset). Return angle is determined solely by which of the paddle's **eight zones** the ball strikes and which of the three speed tiers the rally has reached, giving **seven distinct return velocities** with a flat horizontal band two zones wide at the paddle's center. There is no spin and no other modifier.
- COM's skill self-balances against the score.
- Nickname UI: absent — matches the original hardware (no name display existed), reinforcing that nothing seems unusual yet.
- Phosphor glow enabled (see Tech Design → [Visual treatment](#visual-treatment)).

**Dialogue**

- Fully one-sided — no player response mechanism exists at all in this act.
- COM may pose rhetorical questions but always assumes an answer and continues his own train of thought.
- Content direction: see COM's Arc, above.

**Sequence triggers / outcomes**

- COM wins the match → thanks the player, offers to play again ("nothing else to do") → replays another Denial-config match (loop-bound).
- Player wins the match → COM gets upset → transitions to Anger. This is the first act win, and the first thing written to the persistent checkpoint.

**Win/lose criteria**

- Standard first-to-11, per replica rules.

#### Anger

**Level config**

- Palette (switches immediately after Denial's final dialogue trigger): BG red (`8`), both paddles orange (`9`), ball white (`7`), score/names yellow (`10`).
- Nickname this act: **DUM**.
- Paddle speed increased vs. Denial. Balls are **pinned to speed tier 3** rather than climbing through the rally tiers — COM is throwing his fastest shots from the first frame. Ball count and spawn positions are configurable: the same knob set across all three tests.
- **Scoring model is intercept, not rally:** a paddle contact immediately resolves the point rather than continuing a volley.
- COM's skill self-balances against the score.
- Nickname UI present, upper-left (COM) / upper-right (player) corners — each label sits above its own paddle.
- Phosphor glow disabled — the frame budget goes to the swarm instead. By this point COM has already abandoned any pretense that this is a faithful 1972 machine, so the loss of the period glow reads as intentional.

**Narrative framing** — see COM's Arc, above (proving superiority through power).

**Three tests (same shared "intercept incoming ball(s)" mechanic, reconfigured each time — deliberate choice to reduce code complexity/footprint):**

1. **Test 1 — single fastball:** one high-speed ball from COM's paddle. Block = point for player; miss = point for COM. Always proceeds to Test 2.
2. **Test 2 — two-ball volley:** two balls from COM's side (top + bottom), offset in timing. Each block/miss = 1 point. Always proceeds to Test 3.
3. **Test 3 — the swarm:** balls arrive in staggered groups rather than one all-at-once wave, at varied angles — an intentionally overwhelming moment that stays readable. This is where the act's score (fed by Tests 1–2) resolves to 11.

**Sequence triggers / outcomes**

- COM wins (reaches 11 first) → offers a rematch → entire three-test sequence restarts from Test 1 (loop-bound).
- Player wins → transitions to Bargaining.

**Win/lose criteria**

- Race to 11, cumulative across all three tests.

#### Bargaining

**Level config**

- Palette: BG green (`3`), both paddles yellow (`10`), score/nickname bright green (`11`), ball white (`7`).
- Nickname this act: **SKR**.
- COM's skill self-balances against the score, but a head start selected below does **not** feed that calculation — otherwise spotting COM 10 points would drop him straight to his weakest setting for the whole act, turning a handicap the player accepted into a walkover.
- Phosphor glow enabled.

**Highest code cost of any act:** unlike Denial and Anger, Bargaining carries a pre-match choice system that exists nowhere else in the game. This is a deliberate exception to the engine-footprint priority.

**Pre-match choice sequence** — three sequential selections. The two options are drawn on opposite halves of the playfield; the player moves their paddle up or down to highlight one and presses a button to confirm. The three choice pairs are fixed.

1. **Favors player:** longer player paddle, *or* slower COM paddle.
2. **Favors COM:** COM's points count as 3 each, *or* player spots COM a 10-point head start.
3. **Serve rule:** sudden death (first point wins), *or* COM serves every point — overriding the hardware rule that the ball goes to whoever missed, so the player never gets the receive advantage that scoring normally earns them.

**Sequence triggers / outcomes**

- Match plays to 11 under the selected rules (sudden death replaces race-to-11).
- COM wins → loops back to the three-choice screen.
- Player wins → transitions to Depression.

**Win/lose criteria**

- Race to 11 by default, modified by the selected choices.

#### Depression

**Level config**

- Palette: BG dark blue (`1`), both paddles gray (`5`), score/nickname light blue (`12`), ball white (`7`) — the act is designed to be the easiest to score in, so the ball stays maximally legible.
- Nickname this act: **WHR**.
- COM's skill self-balances against the score.
- Phosphor glow enabled.
- Ball behavior — deliberately tilted to make scoring easy for the player. Two mechanics are in play: (a) the ball approaches very slowly then rebounds fast off the player's paddle; (b) the ball actively seeks/homes toward the player's paddle. **Each new serve randomly selects one** and keeps it until the next serve.

**Narrative framing** — see COM's Arc, above (COM stops caring, confirms his fear of deserving to be shelved).

**Sequence triggers / outcomes**

- Player win threshold: **5 points** (a deliberate "gimme," per COM's own dialogue).
- COM win threshold: **11 points** (asymmetric, favors the player by design).
- Once the player hits 5, COM's realization dialogue sequence starts in the CLI window. Gameplay keeps running in the background (ball moves, player still plays) — but COM doesn't control his paddle, and scoring is disabled until that dialogue sequence finishes, at which point the act transitions to Acceptance. With scoring off, a ball that exits either side simply re-serves under the normal serve rules, so the rally never stops.
- COM reaches 11 before the player reaches 5 → stage loops.

**Win/lose criteria**

- Player: first to 5. COM: first to 11. Explicitly asymmetric.

#### Acceptance

**Level config**

- Palette: BG gray (`5`), both paddles light gray (`6`), score orange (`9`), ball white (`7`). Nickname text also orange, same as score.
- Nickname during play (before the win/custom-name moment): **PLR**.
- **COM holds a single fixed skill level** — the score-based self-balancing used in every previous act is switched off. See "How COM plays," above.
- Phosphor glow enabled.

**Narrative framing** — see COM's Arc and Resolution, above.

**Sequence triggers / outcomes**

- Gameplay: played straight — fair race to 11, no modifiers, minimal dialogue (lowest dialogue density of any act).
- Player wins → creates a custom nickname (replacing every AI-assigned one, including this act's own "PLR"), permanently shown atop the attract screen as a completion badge — name only, no numeric score.
- Player loses → loops, same as every other act.

**Win/lose criteria**

- Standard race to 11, no modifiers.

### Dialogue Trigger Catalog

#### Dialogue System (presentation & mechanics)

- **Presentation:** a CLI/terminal-style window occupying a permanent 32-pixel band along the bottom of the screen, below the playfield (POSIX-style command-window look). Chosen to reduce complexity and lean into an "old tech" aesthetic fitting COM's character. Because the band sits beneath the playfield rather than over it, gameplay is never occluded.
- The window slides up from the bottom edge into the band when opening, and slides back down when closing. When closed, the band is empty.
- Text renders letter-by-letter (typewriter effect) with a blinking cursor; behaves like a rolling terminal scrollback.
- **Sequence model:** opening and closing are their own triggers. A Section runs continuously between its open- and close-trigger; history clears whenever the window closes and reopens. If a new Section's open-trigger fires while the window is already open, it transitions straight into the new content without replaying the open animation.
- **Timing control** (critical for comedic/story pacing): text-display speed, wait events (explicit pauses), and trigger events — all definable per dialogue slot.
- **Colors:** white-on-black is the standard baseline across all stages; per-stage override allowed where useful.
- **Player input boundary:** fully automatic, no button advance/skip — consistent with "no player response mechanism" during gameplay. (Bargaining's paddle-position choice system is a separate gameplay mechanic, not a dialogue-system exception.)

#### Stage-by-stage triggers

**Model:** Stage (whole act) → Section (one CLI open/close cycle) → Line (single output line). Stage-level triggers open Sections; Section-level triggers advance/close Lines. Every trigger is either **Timed** (Short / Med / Long) or a **Game event** (keyword/phrase description). Line content and exact line count are author-written; each entry here defines the trigger framework a Section or Line fires on, not the dialogue itself. Default line-advance (unless a specific beat calls for something else): Timed – Short, i.e. auto-advance shortly after the previous line finishes typing.

**Stage: Intro (pre-Denial reveal)**

*Section 1 — First Contact*

- Open trigger: Game event — "player's score reaches 2 in the opening match, played against an unmanned paddle"
- Lines: author-written; default line-advance trigger (Timed – Short) applies unless a specific line needs a called-out beat.
- **Mid-sequence effect:** at a designated line, COM assumes control of the second paddle — it begins moving while he is still talking, with no announcement. The remaining lines cover him asking for a real game.
- Close trigger: Timed – Med (a beat after the last line finishes, giving the moment room to land)
- Post-close effect: score resets to 0–0; real, counted Denial match begins.

**Stage: Denial (main match, after Intro reveal resets score to 0–0)**

Score-checkpoint Sections — each checkpoint fires once (whichever side reaches it first), branching into a player-reached-it-first variant or a COM-reached-it-first variant:

- **Checkpoint 0 (lead-in):** Game event — "match starts at 0-0." Single fixed Section (no player/COM variant — the match is always tied at this point). Sets the tone for how good COM thinks he is.
- **Checkpoint 5:** Game event — "first side reaches 5 points." Two variants: player-reached-5-first / COM-reached-5-first.
- **Checkpoint 10:** Game event — "first side reaches 10 points." Two variants: player-reached-10-first / COM-reached-10-first.
- **Checkpoint 11 (stage-ending):** Game event — "first side reaches 11 points." Two variants:
  - Player reaches 11 first → win beat, stage ends, transitions to Anger.
  - COM reaches 11 first → win beat (thanks player, offers rematch), stage ends, loops.

Timed non-sequitur pool (fills the gaps between score checkpoints):

- Trigger: Timed – Med, recurring throughout the match independent of score. A score checkpoint firing resets this timer.
- Each firing randomly selects one Section from an author-written pool of boastful non-sequiturs continuing COM's denial-of-his-own-insecurities throughline (pool exists so loop-replays don't feel identical).
- Interrupt behavior: if a non-sequitur Section is actively printing when a score checkpoint fires, the window does not close — it simply stops printing the non-sequitur mid-output and starts printing the score-checkpoint Section instead, in the same open window.

**Stage: Anger**

Fully event-driven, linear sequence — one Section per stage of the test progression, no branching until the final resolution:

1. **Section: Intro** — Open trigger: Game event — "Anger stage begins" (transition from Denial). Reveals the player's new nickname (DUM); COM tells the player they'll regret beating him.
2. **Section: Test 1 setup** — Open trigger: Game event — "Test 1 begins" (after Intro closes). Mostly instructional/taunting — telling the player to catch the incoming fastball.
3. **Section: Test 2 setup** — Open trigger: Game event — "Test 1's point is scored" (either side — no branching by who scored). Introduces the two quick shots.
4. **Section: Test 3 setup (the swarm)** — Open trigger: Game event — "Test 2's two points are both scored." Describes the swarm and tells the player to block them or fail.
5. **Section: Resolution** — Open trigger: Game event — "score reaches 11" (resolves during Test 3). Two variants:
   - COM reaches 11 first → COM-wins message → stage loops (full 3-test sequence restarts).
   - Player reaches 11 first → player-wins message → transitions to Bargaining.

Gating behavior: each Section's dialogue gates/pauses that test's ball-firing action — the Section plays out first, then the test's balls fire (e.g. Test 1's "catch this fastball" instruction fully lands before the ball actually fires). Different from Denial's continuous-background pattern.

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

Simplest structure yet — one continuous Section, interrupted by either of two score triggers:

1. **Section: Intro** — Open trigger: Game event — "Depression stage begins" (transition from Bargaining).
2. **Section: Rambling** — Open trigger: Game event — "Intro closes." A single ongoing rambling Section (matches COM's despair/stopped-caring tone) that continues indefinitely until interrupted by one of:
   - Game event — "player reaches 5 points" → interrupts the rambling, switches to the realization/win Section (gameplay continues scorelessly in the background per the earlier Depression decision) → transitions to Acceptance once that Section finishes.
   - Game event — "COM reaches 11 points" → interrupts the rambling, switches to the COM-win Section → stage loops once that Section finishes.

**Stage: Acceptance**

1. **Section: Intro** — Open trigger: Game event — "Acceptance stage begins" (transition from Depression). COM's realization of his true purpose.
2. **Timed non-sequitur pool** — a few light non-sequiturs on timers: Timed – Med, recurring, randomly selects from an author-written pool of light-toned lines (fitting the resolved, genuine tone — no boasting, no despair).
3. **Resolution — player reaches 11:** win Section plays → player-name-entry UI triggers (the custom nickname) → returns to attract screen with the completion badge now showing the player's custom name.
4. **Resolution — COM reaches 11:** COM-win dialogue plays → stage loops.

### Parking Lot

Ideas and future considerations, kept here instead of quietly dropped:

- A late-game gag where COM's "predict the best volley return" logic is revealed to be structurally the same thing as a natural-language assistant predicting the next word — the punchline being that ping-pong prediction and modern chat AI were always the same trick.
- Related framing: COM's original training task (predict opponent's next move) as a direct analogy to next-word text prediction.
- **The Ghost in the Machine.** Every real Pong board ever shipped had a schematic mislabeling that cross-wired the two paddles' data bits, so player 1's paddle position secretly affected the angle the ball left player 2's paddle — undiscovered until 2013 (see [Reference Materials](#the-ghost-in-the-machine)). A documented, real-world "there was always something wrong inside this machine, and nobody noticed for forty years" — a strong candidate for a late COM reveal.
- Spin as a COM-cheating tell: the 1972 hardware has no way to impart spin, so a ball that curves is proof COM is doing something the machine cannot. Cut from the shipped rulesets, but available if a later act needs an escalation signal.
- Session-length target: rough directional goal of ~20 minutes end-to-end for a clean playthrough, leaning toward the shorter end. Not locked — exact timer values ("Short/Med/Long" in seconds) and expected loop-count per act still need playtesting to calibrate against this target.
- Letting gameplay continue during Anger's and Bargaining's gated dialogue rather than pausing it.
- Randomizing which of the Bargaining choice options appear, rather than the fixed set.
- Anger's swarm as a single all-at-once wave rather than staggered groups — more overwhelming, harder to read.
- **CRT treatment as a player-facing option rather than always-on.** Scanlines are currently specified as permanent for every act. At 128×128 they cannot be faithful — the original's 246 scanlines map onto 96 rows, so one Meta Pong pixel is ~2.56 original scanlines and a real scanline pair is finer than a single pixel we can draw. Any scanline we render is therefore roughly 2.5× too coarse and reads as an applied effect rather than as the picture. Offering density, or the CRT treatment as a whole, as a toggle would turn that limitation into variety instead of a compromise. Deferred, not rejected.

---

## Tech Design

*Tech Design describes how the game gets built to match Game Design — rendering/visuals, sound, physics, and translating the real Pong hardware behavior into Lua/PICO-8. Game Design is the source of truth: implementation details here never originate a design change; if something here implies one, it gets resolved in Game Design first.*

### Overview

- **Platform:** PICO-8 **0.2.7** (cart format `version 43`)
- **Language:** Lua
- **Frame rate:** 60 fps (`_update60`) — matches the original machine's 60.05 Hz non-interlaced field rate, and the entire velocity model below is expressed in units per 60 Hz frame
- **Repository:** [pong.p8](https://github.com/akinlin/Pico_Games/blob/master/pong.p8)

The cart is two small games running side by side, coordinated by a thin state-machine layer:

| System | Responsibility | Key objects |
|---|---|---|
| Pong engine | Arcade ball/paddle/wall physics, AI difficulty | `pong`, `wall`, `ball`, `ai_levels` |
| Narrative engine | CLI dialogue driving COM's five-act arc | `stage`, `section`, `line`, `textbox` |
| Orchestration | Owns the top-level screen, coordinates the two per act | `game_manager`, `level` |

### Playfield & geometry

The original playfield is **375 clocks × 246 scanlines displayed at 4:3** — the pixels are not square, one scanline being 1.143× taller than one clock is wide. Mapping that onto a square 128×128 area would change every return angle and invalidate the velocity model.

The screen is therefore split:

| Region | Rows | Purpose |
|---|---|---|
| Playfield | 0–95 | 128×96 — exactly 4:3, so the original angle set is preserved |
| Terminal band | 96–127 | 32-pixel permanent home for the CLI dialogue window |

Scale factors: **0.3413 px per horizontal clock**, **0.3902 px per scanline**. Their ratio is 1.143, which is precisely the pixel-aspect correction — so angles carry over exactly.

| Element | Original | Meta Pong |
|---|---|---|
| Paddle height | 15 scanlines | **6 px** |
| Paddle width | 4 clocks | **1 px** |
| Ball | 4 clocks × 4 lines | **2 × 2 px** |
| Net | 1 clock wide, 4 on / 4 off | 1 px wide, 2 on / 2 off |
| Net position | H=256 | **x = 64** |
| Player 1 (COM) paddle | H=128 | **x = 20** |
| Player 2 (human) paddle | H=384 | **x = 108** |
| Paddle separation | 256 clocks | **88 px** |

Paddle height and the positional values above follow the scale factors directly. Ball, net and paddle *width* are rounded up to the minimum legible size — strict scaling would put them below one pixel — so those three are deliberate departures rather than derived values. Ball size in particular has no effect on the angle model, which depends only on contact position and rally tier.

The original picture sits slightly left of true center (visual center H≈267 against a net at H=256) — a documented hardware defect. Meta Pong centers the net properly and places the paddles symmetrically about it, at 44 px either side.

**Paddle travel limits.** The original paddles cannot reach the extreme top or bottom of the field. The gap size is not documented in any surviving source, so Meta Pong uses **one paddle height (6 px) of dead zone at each end**: paddle top-edge `y` ranges from 6 to 84.

**Fixed-point positions are mandatory.** At this scale the ball moves **sub-pixel** on most frames (see the speed table below). Ball position is stored as a fractional value — PICO-8 numbers are natively 16.16 fixed point, so this is free — and rounded only at draw time. Integer pixel steps cannot reproduce the angle set.

### Architecture

**Top-level states:**

| State | Entered from | Behavior | Exits to |
|---|---|---|---|
| `attract` | boot; return from a completed run | Ball bounces off all four walls (two side walls are added to `walls[]` in this state and removed on entering `level`); net drawn; previous match's score retained, 0–0 on cold boot; paddles hidden; sound muted; completion badge shown if a persisted `completion_name` exists | Any button press → `level` |
| `level` | `attract` | Runs the current act's `pong` + `stage` concurrently | Act win → advance/complete; act loss → reset & loop |

**Resolving a level result:**

| Outcome | `level_index` | Result |
|---|---|---|
| Win, acts 1–4 (Denial–Depression) | `+1` | Load next act's level; stay in `level` state |
| Win, act 5 (Acceptance) | → 5 | Name entry → persist completion + name → `attract` |
| Loss, any act | unchanged | Reset current level (fresh dialogue + pong state), replay same act |

On entering `level` from `attract`, `level_index` is set to one past the last **persisted, completed** act (or `1`/Denial with no checkpoint) — returning players resume rather than restarting. A checkpoint of `5` means the game has been completed, and start begins a fresh run at Denial with the badge left in place.

**Per-act configuration.** One Pong engine is parameterized per act rather than forked. Each `level` owns a Customization config, applied to its `pong` instance on load:

| Axis | Field | Example use |
|---|---|---|
| Paddle size | `paddle_height` (per side) | Bargaining: longer player paddle |
| Paddle motion | `paddle_max_speed`, `paddle_accel` (per side) | Anger: faster paddles. Bargaining: slower COM paddle |
| Ball count | `ball_count`, spawn table | Anger: 1 → 2 → staggered swarm |
| Ball behavior | `ball_mode` (`replica`, `slow_fast`, `homing`), `ball_mode_pool` | Depression: pool of `slow_fast` + `homing`, one drawn per serve |
| Ball speed | `speed_tier_pin` — pins the rally tier instead of letting it climb | Anger: pinned to tier 3 |
| Win condition | `win_score_player`, `win_score_com`, `sudden_death` | Depression: 5 vs. 11. Bargaining: sudden death |
| Scoring | `scoring_model` (`rally` / `intercept`), `score_multiplier_com`, `initial_score_com`, `scoring_enabled` | Anger: `intercept` — a paddle contact resolves the point. Bargaining: 3× COM points, 10-point head start. Depression: scoring off during the closing dialogue |
| Serve | `com_serves_every_point` | Bargaining choice 3 |
| AI | `ai_enabled`, `ai_mode` (`self_balancing` / `fixed`), `ai_tier` | Denial opens with `ai_enabled = false` (unmanned paddle) and the Intro stage switches it on mid-Section. Acceptance: `fixed`. Depression closing: `ai_enabled = false` |
| Rendering | `palette` (per-act role colours), `nickname`, `phosphor_mode` (`off`/`ball`/`full`) | Per-act colors; phosphor `off` in Anger |

**Persistence.** Two values survive across sessions, via `cartdata("akinlin_metapong_1")`:

| Value | Storage | Written | Read |
|---|---|---|---|
| `furthest_completed_act` | `dset(0, n)` / `dget(0)` — number 0–5, where 5 means the game is finished | on each act win | on `attract` load, sets resume `level_index` |
| `completion_name` | 3 bytes at `0x5e04`, written with `poke(0x5e04, a, b, c)` and read with `peek(0x5e04, 3)` | on Acceptance win | on `attract` load, drives the badge display |

`cartdata` provides 64 slots of 4 bytes each (256 bytes total), and each slot holds **one 32-bit 16.16 fixed-point number** — a string cannot be stored directly. The name is therefore stored as **three indices into the game's own alphabet string** (0–35 for A–Z and 0–9) rather than raw character codes: one byte each, immune to glyph and case handling, and trivially validated on load. Bit-shift packing is not used — `<<16` overflows the 16.16 range.

*This is one of the reasons the cart targets 0.2.7: releases before it had a bug where `dset()` was not flushed when data changed more than once in the last second, which can silently drop these writes.*

**Name entry.** Three characters, button-driven: up/down cycles the current character through the alphabet, left/right moves the cursor, ❎ confirms. `btnp()` auto-repeat timing is tuned via `0x5f5c` (delay) and `0x5f5d` (interval). Three characters matches the length of every AI-assigned nickname (DUM / SKR / WHR / PLR). Keyboard input (`stat(30)`/`stat(31)`) is not used: it requires devkit mode, displays a warning banner to BBS players, and does not exist on handheld or mobile targets.

**Pre-match choice screen.** Bargaining's choice system is the only component in the game that takes structured player input during a match setup, and the largest single piece of act-specific code. It renders two labelled options on opposite halves of the playfield, tracks which is highlighted from the player's paddle position, and commits on button press. It runs inside `level` as a gate ahead of the match rather than as a top-level state, so the dialogue window and palette stay live behind it. Each confirmation fires a game event that advances the narrative engine to the next choice Section.

**Score display.** Two digits per side drawn in the upper playfield, mirroring the original's placement either side of the net. Scores are owned by the `pong` instance and persist through `attract`, where they show the previous match's result.

### The Pong Engine

#### Ball motion and the velocity model

Vertical and horizontal velocity come from two completely independent sources, exactly as in the original hardware. This is what produces the machine's characteristic 42 distinct velocity vectors:

**7 vertical states × 3 horizontal speed tiers × 2 horizontal directions = 42**

**Horizontal speed** is set by a rally hit counter with three discrete tiers. There is no continuous acceleration.

| Rally hit count | Tier | Speed |
|---|---|---|
| < 4 | 1 | 0.341 px/frame |
| 4–11 | 2 | 0.683 px/frame |
| ≥ 12 | 3 | 1.024 px/frame |

The counter saturates at 12 and resets to tier 1 whenever a point is scored or a new match begins. A full cross-court traverse takes **4.3 s / 2.1 s / 1.4 s** at the three tiers.

**Vertical speed** is set solely by which of the paddle's eight zones the ball strikes. The paddle is 6 px tall, subdivided into 8 zones, which map to 7 distinct return velocities:

| Zone (top first) | Vertical velocity |
|---|---|
| 1 | 1.171 px/frame up |
| 2 | 0.780 up |
| 3 | 0.390 up |
| **4** | **0 — horizontal** |
| **5** | **0 — horizontal** |
| 6 | 0.390 down |
| 7 | 0.780 down |
| 8 | 1.171 down |

Note that **two adjacent center zones both return the ball horizontally** — the flat-return band is a quarter of the paddle face, the widest single feature on it, not a thin sweet spot.

The eight zones are equal, dividing the 6 px paddle into bands of **0.75 px** each — narrower than the ball itself. Zone selection therefore uses the **fractional** contact offset between the ball's center and the paddle's top edge, never a rounded pixel coordinate. This is the place where fixed-point positioning is most load-bearing: rounding here would collapse eight zones into six and destroy the flat center band.

Because the two axes are independent, **the same paddle zone returns a different angle at different rally speeds**, and higher rally speeds produce *shallower* angles:

| Zone offset | Tier 1 | Tier 2 | Tier 3 |
|---|---|---|---|
| Center | 0° | 0° | 0° |
| ±1 | 48.8° | 29.7° | 20.9° |
| ±2 | 66.4° | 48.8° | 37.3° |
| ±3 (edges) | 73.7° | 59.7° | 48.8° |

Implemented as a flat lookup — 7 vertical values × 3 horizontal values. No trigonometry, no per-hit angle math.

**There is no spin.** The original paddle is an analog potentiometer with no velocity signal anywhere in the circuit, so direction of travel at contact cannot and does not affect the return. Return angle is determined entirely by zone and tier.

#### Serve

| Rule | Behavior |
|---|---|
| Delay | ~1.7 s between the point being scored and the ball reappearing |
| Position | Just right of the net — **x = 66**, two pixels clear of it |
| Direction | Horizontal direction is unchanged by a miss, so **the ball is served toward whoever missed it** |
| Vertical velocity | Whatever it was at the moment of the miss |
| Vertical position | The ball continues to travel and bounce vertically, invisibly, throughout the serve delay — so its height on reappearance is effectively arbitrary. This is why the original's serve feels random, and it is reproduced deliberately |
| First serve of a match | Always maximum vertical speed (±1.171 px/frame), the steepest angle the model can produce, at horizontal tier 1 |

#### Collision

| Component | Behavior | Key functions |
|---|---|---|
| Walls | Top/bottom playfield bounds and both paddles share one collidable shape. In `attract` two side walls are added so the ball bounces off all four edges; in `level` they are removed and the sides become scoring exits | `walls[]` — `x, y, width, height` |
| Model | A single model throughout all five acts: line-segment intersection between the ball's per-frame movement vector and each wall's near edge, expanded by ball radius. Resolves corners as reliably as flat edges. Chosen because it most closely matches the original hardware's rectangle-region approach, and because it is inherently tunneling-proof at sub-pixel speeds | `ball_intercept()`, `intercept()` |
| Multi-ball | The engine operates on a collection of balls, not a single instance, so Anger's three tests are configuration rather than new code. Each ball carries its own position, velocity, tier counter and behavior mode | `balls[]` |

Inner-loop discipline for the swarm: cache globals and table fields into locals, use numeric `for` rather than `foreach`, reject with a cheap AABB test before the exact segment test, and never call `sqrt()` — compare squared distances.

#### AI

| Component | Behavior | Key variables |
|---|---|---|
| Difficulty tiers | Discrete tiers, each pairing a reaction delay with an aiming error | `ai_levels[]`, `ai_reaction`, `ai_error` |
| Tier selection | `self_balancing` mode indexes the tier by score differential, so COM weakens as he pulls ahead and sharpens as he falls behind. `fixed` mode holds one tier for the whole match | `ai_mode`, `ai_tier` |
| Targeting | Predicts the ball's future intercept point rather than tracking it live; re-predicts only on direction change or after enough reaction time has elapsed; jitters the aim by the current tier's error, scaled by how close the ball is | `predict()`, `predict_wall` |

Acceptance is the only act that uses `fixed` mode. See Game Design → [How COM plays](#how-com-plays--fairness-as-a-story-mechanic).

#### Visual treatment

| Element | Implementation |
|---|---|
| Per-act palette | **Two** 16-byte tables per act — the base display palette at `0x5f10` and the scanline palette at `0x5f60` — each written with a single multi-value `poke()`. Because they target the *display* palette they recolor the entire frame including already-drawn pixels, at zero per-object cost. Elements draw in **role indices** — `0` background, `1` paddle/net, `2` ball, `3` score/nickname/dialogue text — which the tables map onto each act's real colors. A display-palette swap remaps *stored pixel values*, so anything needing its own color needs its own index; paddles, net and ball sharing one color would be indistinguishable to the remap. Both tables must be swapped together on act load |
| Palette contrast rule | A scanline-palette entry must remain distinguishable from the **darkened background**, not merely be lower in luminance. PICO-8 has only two greens, so Bargaining's bright-green score has no darker sibling that isn't its own background — darkening it to `3` made the score vanish on alternate lines. Where no darker color survives the test, shift hue or leave the entry undarkened |
| CRT scanlines | Per-line palette hardware: `poke(0x5f5f, 0x10)`, scanline palette at `0x5f60`–`0x5f6f`, per-line selection bitfield at `0x5f70`–`0x5f7f`. **Scoped to the score and the terminal band — never the game area.** Two mechanisms enforce this together: the bitfield enables only the score's rows and rows 96–127, and the scanline palette is *identity* for background, paddles and ball, so no enabled row can tint them whatever else changes. Density 1/8, with a slow phase crawl and an infrequent (7–17 s) horizontal tear that sweeps in roughly half a second. **Rationale:** a faithful scanline is impossible at this resolution — the original's 246 scanlines map onto 96 rows, so a real scanline pair is finer than one pixel we can draw, and anything we render is ~2.5× too coarse. An earlier full-screen version at 50% coverage, animated, caused eye strain and posed a photosensitivity risk. Paddles, net and ball are plain solid color. Two caveats: `0x5f60`–`0x5f6f` is shared with `fillp`'s secondary palette, so the two cannot both be used; and **these addresses are undocumented in the PICO-8 manual** (confirmed absent in 0.2.7), so behavior should be re-verified against any future release |
| Score digits | `\^w\^t` — wide + tall, 8 × 12 px, solid. **Not** `\^p` (pinball), which adds stripey mode and renders the digits dotted; the original machine's score is solid block numerals |
| Phosphor glow | Three-state per-act axis `phosphor_mode` — `off` / `ball` / `full` — not a boolean, because the two techniques turned out to be different design choices rather than two implementations of one idea. **`full`** blends the whole previous frame, stashed in the (otherwise unused) spritesheet and redrawn beneath the new frame through a dim mapping where every colour funnels `paddle`/`ball`/`score` → `trail1` → `trail2` → background, so nothing can leave a permanent smear. Everything that moves glows, including score digits and dialogue text. **Measured at 29% of frame** with one ball and static dialogue, against the ~27% predicted below. **`ball`** trails only the ball, from a three-slot position history sampled every 3 frames, and costs **4%**. Enabled in Denial, Bargaining, Depression and Acceptance; `off` in Anger, where the frame goes to the swarm instead |
| Trail separation rule | A trail dot is drawn only when total displacement over the sample window is **≥ 2 px**. Below that it cannot separate from a 2 × 2 ball and reads as a *fatter ball* rather than a trail — which is also physically correct, since a slow spot on a CRT overlaps its own afterglow and brightens rather than smears. The effect is therefore absent on slow flat rallies and lengthens with speed |
| Palette reset hazard | `pal()` with no arguments resets **all three** palettes — draw, display *and* secondary — wiping both the act's display palette at `0x5f10` and the scanline palette at `0x5f60`. Restore individual draw entries explicitly instead. The symptom is an act rendering in raw role indices: green-on-black |
| Nickname UI | Text in the upper screen corners from Anger onward, populated by the narrative system |

#### Audio

Reproducing the original's three sounds, all of which were taps off the vertical ball-position counter rather than a dedicated oscillator:

| Sound | Trigger | Frequency | Duration |
|---|---|---|---|
| Hit | Ball contacts a paddle | ~492 Hz | ~16 ms |
| Bounce | Ball contacts the top or bottom bound | ~246 Hz | ~16 ms |
| Score | Ball passes a paddle and exits the field | ~246 Hz | ~240 ms |

All three are muted in `attract`. The narrative engine adds a short cue per printed character or line.

### The Narrative / Dialogue Engine

**Data model:**

| Object | Scope |
|---|---|
| `stage` | One per act, plus the pre-Denial Intro — six in total. The Intro is owned by Denial's `level`, which loads it first and swaps to Denial's own `stage` when the Intro's close trigger fires and the score resets |
| `section` | One open/close cycle of the CLI window |
| `line` | One rendered line of output |

Each act's `stage` plugs in its own state machine (`init`/`change_state`/`update`/`states`) rather than forking a base class, so per-act behavior — Denial's score-checkpoint branching against Anger's linear gated sequence — is authored independently against a shared framework.

**Trigger types**, per the Dialogue Trigger Catalog:

| Trigger type | Behavior | Example |
|---|---|---|
| Timed | Auto-advances after a duration (Short / Med / Long) | Default line-advance |
| Game event | Advances or opens in response to gameplay state | Score checkpoint reached; act transition |

**Textbox behavior:**

| Property | Definition |
|---|---|
| Position | Occupies the 32-px terminal band at rows 96–127, beneath the playfield |
| States | `closed → opening → open → closing` |
| Motion | Slides up from the bottom edge into the band on open, back down on close |
| Text reveal | Letter-by-letter typewriter effect, blinking cursor, rolling terminal scrollback |
| Callback | Notifies the owning `level` when each animation completes, so the next Section can load |
| Audio | Short cue per printed character or line |

Because the band sits below the playfield rather than over it, no transparency is required and gameplay is never occluded.

### Resource budget

| Resource | Ceiling | Notes |
|---|---|---|
| Code tokens | **8,192** | A whole string counts as **1 token**, so dialogue is nearly free here |
| Characters | **65,535** | **This is the real constraint on dialogue volume** — every line of COM's script spends against it directly |
| Compressed code | 15,360 bytes | Only enforced for `.p8.png` / `.p8.rom` export |
| Sprites | 256 | |
| SFX / music | 64 / 64 | |
| CPU | **139,810 cycles per frame** at 60 fps | Half the 30 fps budget |

The two budgets that actually bind are **characters** (dialogue) and **CPU during Anger's swarm**. Estimated worst-case frame:

| Load | Cycles | % of frame |
|---|---|---|
| `cls()` | 2,052 | 1.5% |
| 40 balls, swept collision | ~20,000 | ~14% |
| Drawing 40 balls | ~1,500 | ~1% |
| Scanlines | ~0 | ~0% |
| Phosphor *(disabled in Anger)* | ~33,000 | ~24% est. / **29% measured** (`full` mode; `ball` mode measures 4%) |

Anger therefore runs at roughly **17%** of frame before dialogue, AI and paddle costs. The four acts that do run phosphor carry it against a single ball rather than forty, landing near **27%**. Both figures are estimates derived from published per-operation cycle costs rather than measurements, and the cycle-per-frame convention used here (2²³ cycles/second ÷ 60) is the community reading of the manual's "8 MHz virtual CPU," not a figure the manual states directly.

---

## Reference Materials

*Historical and hardware source material — this is where facts get sourced from, not where design decisions live.*

### Background

Computer Space, the first coin-operated arcade video game, was designed by Nolan Bushnell and Ted Dabney under their Syzygy partnership and manufactured by Nutting Associates in 1971. It sold around 1,300 units — a commercial disappointment, but enough to convince its creators there was an industry here. In 1972 the pair founded Atari, and Bushnell hired Allan Alcorn to build a TTL circuit board intended as a training exercise for a developer he expected to need on real projects later. The game Alcorn produced turned out to be genuinely fun, and Bushnell and Dabney decided to market it instead.

![1972 Pong Arcade Machine](https://upload.wikimedia.org/wikipedia/commons/thumb/3/32/Signed_Pong_Cabinet.jpg/500px-Signed_Pong_Cabinet.jpg)

### Tidbits

- Syzygy was the name of Bushnell and Dabney's original partnership. The name was already claimed when they went to incorporate, so Bushnell chose Atari instead — making Pong the first game released under the Atari name (a possible tie-back for the AI backstory: Syzygy as a shell for the original project).
- Alcorn hired a teenage Steve Jobs at Atari in 1974. Alcorn himself later became an Apple Fellow.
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
- Glenn Cowan, then 19, was the American player whose accidental ride on the Chinese team's bus — and the gift he received from world champion Zhuang Zedong — became the incident that triggered the invitation.
- The reading that the U.S. intended ping pong as an olive branch while still hoping to beat China at their own game is an **interpretation**, not a documented plan. It is useful to COM's backstory precisely because it is the kind of thing that sounds sourced and isn't.

*Note: Pong postdates all of this. The first machine was installed at Andy Capp's Tavern in August 1972, sixteen months after the China trip — so any story in which the machine trained the 1971 team is fiction. See COM's Origin.*

### ARPANET / DARPA note

The Advanced Research Projects Agency was renamed the **Defense** Advanced Research Projects Agency (DARPA) in 1972 — the same year Pong was built — and the network it had funded since 1969 was often informally called DARPAnet from then on.

Two details make this useful to COM's ARPA origin theory. First, ARPA's Information Processing Techniques Office was the primary funder of American AI research through this period, including pattern-recognition and speech-understanding work, so "an ARPA project about predicting patterns" is period-plausible in a way most conspiracy framings are not. Second, ARPANET's growth through the 1970s gives the story a mechanism for COM's decades of dormant "incubation" without requiring anyone to explain it.

---

### Original 1972 hardware behavior

Everything below is sourced from gate-level analyses of the real Pong E board — Hugo Holden's circuit analysis, Stephen Edwards' Columbia reconstruction, and MAME's transcribed netlist. Where those sources disagree with each other or with popular retellings, the disagreement is called out.

#### Video timing

- Crystal 14.318 MHz ÷ 2 → master clock **7.159 MHz**
- Line = **455 clocks** = 63.5 µs → horizontal frequency 15.734 kHz (exactly NTSC)
- Field = **262 lines** → **60.05 Hz**, **non-interlaced** — each field is scanned on top of itself rather than alternating, producing the characteristically coarse raster
- Horizontal blanking 80 clocks, vertical blanking 16 lines → **active playfield 375 clocks × 246 lines**, displayed at 4:3

Because 375 × 246 is displayed as 4:3, **one scanline is 1.143× taller than one clock is wide**. The pixels are not square, and any recreation that ignores this will change every return angle.

#### Object dimensions

| Object | Width | Height |
|---|---|---|
| Ball | 4 clocks | 4 scanlines |
| Paddle | 4 clocks | 15 scanlines |
| Net | 1 clock | 4 lines on / 4 lines off |
| Score digit | 32 clocks | ~32 lines |

Paddle 1 sits at H=128, the net at H=256, paddle 2 at H=384. Active video runs from clock 80 to 454, so the **visual center is H≈267, not 256** — the whole picture sits slightly left of center. Holden lists this as the board's first known defect: "Picture centres to the left, making monitor H hold setting difficult."

#### Paddle zones and return angle

The paddle is **15 scanlines tall**. A 7493 counter counts those lines while the paddle is drawn; **the least-significant bit is discarded**, and only the top three bits reach the encoder — giving **8 hit zones of 2 scanlines each** (the last is 1 line). A 7483 adder then adds 6 or 7 depending on the most significant bit, producing **7 distinct return velocities**:

| Paddle lines (top first) | Zone height | Load value | Vertical velocity |
|---|---|---|---|
| 0–1 | 2 | 13 | 3 lines/frame up |
| 2–3 | 2 | 12 | 2 up |
| 4–5 | 2 | 11 | 1 up |
| **6–7** | 2 | **10** | **0 — horizontal** |
| **8–9** | 2 | **10** | **0 — horizontal** |
| 10–11 | 2 | 9 | 1 down |
| 12–13 | 2 | 8 | 2 down |
| 14 | 1 | 7 | 3 down |

So the paddle has **8 zones producing 7 velocities**, and the horizontal-return band is **two zones wide** — 4 of 15 scanlines, 27% of the paddle face, and the widest single feature on it.

> **On the "seven segments vs. eight segments" confusion.** Alcorn is widely quoted as saying he "divided the paddle into eight segments… the center segment**s** return the ball at a 90° angle in relation to the paddle, while the outer segments return the ball at smaller angles." That is correct — note the plural, and note that "90° in relation to the paddle" means *perpendicular to the paddle*, i.e. traveling horizontally, not vertically. Gameplay guides that describe "seven blocks with a single middle block" have the right count of *outcomes* but are wrong that the center is one block.
>
> The decisive evidence is the Chicago Coin clone, which omitted the inverter gate C4. That changes the formula to `code + 6 + MSB`, yielding load values 6, 7, 8, 9, 11, 12, 13, 14 — **with 10 absent**. Holden reports that on that machine "the ball could never travel horizontally," which is exactly what the table above predicts.

**Return angle depends on rally speed.** Vertical velocity comes only from hit position (7 states); horizontal velocity comes only from the hit counter (3 tiers). They are independent circuits, so the same paddle zone returns a different angle at different rally speeds — and faster rallies produce **shallower** angles, because the vertical component is fixed while the horizontal component grows.

| Hit zone | Volleys 1–3 | Volleys 4–11 | Volleys 12+ |
|---|---|---|---|
| Center (2 zones) | 0° | 0° | 0° |
| ±1 line | 48.8° | 29.7° | 20.9° |
| ±2 lines | 66.4° | 48.8° | 37.3° |
| ±3 lines (edges) | 73.7° | 59.7° | 48.8° |

> ⚠️ Gameplay guides commonly state that volleys 12+ use "the steepest settings." This is backwards.

#### The 42 velocity vectors

Holden: *"Despite the lack of software, the ball in the game can have 42 distinct velocity vectors or directions and speeds."*

**7 vertical states × 3 horizontal speeds × 2 horizontal directions = 42.** Holden reaches the same total by a different route: 9 vectors per quadrant × 4 quadrants = 36, plus 6 purely horizontal vectors = 42.

#### Ball speed

Three discrete tiers. **No continuous acceleration.**

| Rally hit count | Horizontal movement per frame |
|---|---|
| < 4 | 1 clock |
| 4–11 | 2 clocks |
| ≥ 12 | 3 clocks |

The counter saturates at 12 and never goes higher. Speed resets to tier 1 on **any** point scored, and on coin insertion.

> ⚠️ **Sources disagree on the values.** Edwards and MAME's netlist give 1 / 2 / 3 clocks per frame (a 3× speed-up over a rally). Holden, who measured a real machine with a scope, gives 2 / 3 / 4 (a 2× speed-up); his 1.0 / 1.6 / 2.1 m/s readings sit much closer to 2:3:4 than to 1:2:3, though not exactly on it. Meta Pong uses **1 / 2 / 3**, on the weight of two independent gate-level sources.

#### Serve rules

- **Delay ≈ 1.7 s**, computed from the real 330 kΩ / 4.7 µF components. Holden estimates "about 1.5 seconds."
- **Position:** just right of the net — roughly 6 clock units.
- **Vertical velocity:** whatever it was at the moment of the miss. The three velocity latches are only clocked on a hit, so they hold the last hit's data.
- **Horizontal direction:** unchanged by a miss, so **the ball is served toward the player who missed it**. The left/right flip-flop is clocked through a gate that is dead during gameplay, so a miss cannot flip direction.
- **Vertical position is effectively arbitrary.** Only the *horizontal* counters are held reset during the serve delay. The vertical counter keeps running and keeps bouncing off the top and bottom for the full ~1.7 s while the ball is invisible — 102–306 lines of travel on a 246-line field. This is why the original's serve feels random.
- **First serve of a match:** the velocity latches are held at zero throughout attract mode, so on the first serve they read 000 — which the adder turns into load 7 or 13. **The opening serve always comes out at maximum vertical speed, the steepest angle the machine can produce.** Horizontal speed is reset to tier 1 by the coin.

#### Scoring

- An operator switch on the PCB selects a winning score of **11 or 15**. Eleven is the common default and what appears in most gameplay footage, but it is a setting, not a rule of the game.
- **The score display retains the previous match's score through attract mode.** The counters are reset on coin insertion, not at game over — so the between-match screen always shows one player on the winning score.
- Two 7490 decade counters plus a flip-flop for the tens digit, multiplexed through a 7448 BCD-to-seven-segment driver. Digits are 32 clocks wide; the left score occupies H 128–191 and the right H 320–383 — very nearly symmetric about the net at H=256, off by a single clock.

#### Paddle behavior and the travel defect

- **The paddle has no speed.** Position is set by an analog 5 kΩ potentiometer feeding a 555 one-shot triggered at the start of each vertical blank. The paddle is **absolutely positioned, instantaneous, with no velocity, acceleration or inertia** — it can travel from top to bottom in a single frame if the player spins the knob fast enough. This is the single largest difference between the original and any button-controlled recreation.
- **The paddles cannot reach the extremes of vertical travel.** Alcorn, in a 2013 Q&A: *"The problem you noticed about the paddle not going all the way to the top was left in because without it good players could monopolize the game. Our motto was 'if you can't fix it, call it a feature.'"* Holden disputes this in the same document, arguing the real purpose was to prevent the ball becoming latched in the vertical blanking interval — a documented lock-up requiring a power cycle.
- Wikipedia and the popular retelling describe the gap as being at the **top only**; Holden and Falstad both report a gap at **both** ends. The top is the famous one.
- **The size of the gap is not documented in any surviving source**, and is not derivable — MAME's potentiometer value is annotated `// This is a guess!!`.

#### Sound

Three sounds, all taps off the vertical ball-position counter rather than a dedicated oscillator — Alcorn's famous "the sound was free, it was already in the circuit."

| Sound | Trigger | Frequency | Duration |
|---|---|---|---|
| Hit | Ball and paddle coincident | ~492 Hz | ~16 ms (one field) |
| Bounce | Ball coincident with vertical blanking (top/bottom) | ~246 Hz | ~16 ms (one field) |
| Score | Ball video coincident with horizontal blanking | ~246 Hz | ~240 ms |

All sound is muted in attract mode.

> ⚠️ Edwards gives the bounce sound as ~980 Hz, which is internally inconsistent with his own hit-sound figure — the bounce tap is a *lower* bit-rate tap and cannot be an octave higher. Holden's figures are self-consistent, match MAME's tap assignments, and were measured on a real machine with a scope.

#### Attract mode

Holden: *"The ATRACT input is used when the game is not in use. It results in the ball being visible and bouncing around the screen and the player bats and scores are missing. It was done this way to attract people to the machine."*

The netlist refines this:

- **Ball:** visible, bouncing off **all four** edges. During play the ball only bounces off top and bottom; in attract, the score signal is passed through to the left/right flip-flop, adding side-wall bounces.
- **Paddles:** hidden.
- **Scores:** **retained from the last match** — this contradicts Holden's summary sentence above, but his own detailed section and the netlist agree the scores stay up.
- **Sound:** muted.
- **Trajectory:** the velocity latches are held at zero, forcing maximum vertical speed, and the hit counter never advances, so horizontal stays at tier 1. The attract ball therefore travels at **73.7° from horizontal — the steepest angle the machine can produce.**

On its origin, Alcorn: *"The attract mode was Nolan's idea. He told me that the controls must have no effect otherwise a child will sit there all day turning the knob. It took very few gates to make it work."*

#### The Ghost in the Machine

On **every real Pong E board ever shipped**, pins 1 and 10 of IC A6 were mislabelled on the schematic, cross-wiring the B data bits of the two paddles. The consequence: **player 1's paddle position affects the angle the ball leaves player 2's paddle, and vice versa.** When the paddles are more than 16 scanlines apart — which is most of the time — each paddle collapses from 8 zones to only **3 distinct vertical-motion states**, with the horizontal-return band displaced off-center.

It was not discovered until 2013, by William Buchholz, and is documented in Holden's analysis.

The practical implication for any recreation: a faithful reproduction of the *schematic* does not match the *machine* anybody actually played.

#### Flow chart of the original arcade machine

![Original arcade machine flow chart](https://user-images.githubusercontent.com/4650788/209723306-8119b8ca-ec1d-4dd5-bdd4-2bd5e5420fff.png)

[Created with apps.diagrams.net](https://app.diagrams.net/)

### Screen artifacts (CRT reference)

Phosphor afterglow and horizontal scan lines:

![Screen artifact examples](http://www.e-basteln.de/img/pong/upscaler_detail.jpg)

### Media

- [Pong — Wikipedia](https://en.wikipedia.org/wiki/Pong)
- [50 Years of Fun with Pong — Computer History Museum](https://computerhistory.org/blog/50-years-of-fun-with-pong/)
- [Original 1972 gameplay video](https://www.youtube.com/watch?v=fiShX2pTz9A)

![Pong gameplay](https://upload.wikimedia.org/wikipedia/commons/6/62/Pong_Game_Test2.gif) ![PICO-8 build screenshot](https://user-images.githubusercontent.com/4650788/209788733-1b88bb5f-b2fc-409a-86d7-1afae3868ff3.png)

### Hardware sources

Ordered by technical authority:

- [Hugo Holden — *Atari Pong E Circuit Analysis & Lawn Tennis* (PDF)](https://www.pong-story.com/LAWN_TENNIS.pdf) — reverse-engineered from real PCBs, with oscillograms and a 2013 Q&A with Alcorn. The single most authoritative source, though its tables are embedded images.
- [Stephen Edwards — *Reconstructing Pong on an FPGA*, Columbia CUCS-023-12 (PDF)](https://www.cs.columbia.edu/~sedwards/papers/edwards2012reconstructing.pdf) — academic gate-level analysis.
- [MAME `nl_pong.cpp`](https://github.com/mamedev/mame/blob/master/src/mame/atari/nl_pong.cpp) — executable gate-level netlist transcribed from the original schematics.
- [Falstad — Pong circuit simulator](https://www.falstad.com/pong/)
- [Ricardo Ramos — Pong board schematic redraw](https://ricardoramos.me/pong-board/)
- [Dan Boris on the Pong scoring system — AtariAge](https://forums.atariage.com/topic/225925-the-pong-scoring-system-game-ends-at-11/)
- [Pong Mechanics Wiki](https://gamemechanics.fandom.com/wiki/Pong) — general overview.
- [Gamesver — how the algorithm works](https://www.gamesver.com/how-to-win-at-pong-arcade-video-game-tips-tricks-strategies/) — useful gameplay observations, but **unreliable on technical detail**: it inverts the angle/speed relationship and its serve description does not match the hardware.

### Development references

- **Class diagram:** [Game Class Relationships](https://drive.google.com/file/d/10m8-LnTl3KZsYhIZ8uv-d-73zMB_cP55/view?usp=sharing)
- **PICO-8 documentation:** [manual](https://www.lexaloffle.com/dl/docs/pico-8_manual.html) · [changelog](https://www.lexaloffle.com/dl/docs/pico-8_changelog.txt) · [PICO-8 Wiki memory map](https://pico8wiki.com/index.php?title=Memory)
- **Helpful development and math guides:** [Javascript Pong Tutorial](https://codeincomplete.com/articles/javascript-pong/) · [Machine Specs](https://www.arcade-history.com/?n=pong&page=detail&id=2007)
- **Issue tracker:** [github.com/akinlin/Pico_Games/issues](https://github.com/akinlin/Pico_Games/issues)