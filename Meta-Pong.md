Meta Pong is a Pong copy that adds a narrative AI and new types of gameplay.

The original idea was to pick a simple game that I could create with PICO-8 and launch as a solo developer. I chose to make the original 1972 Pong arcade machine. I wanted to see how close I could get to replicating the original experience, but since it is only a two player game I would also need to add an AI as the COM player. Adding this would mean it wouldn't be an exact replica, and I didn't want to force people to have to team-up just to play the game. I decided to lean into the AI aspect and give it a personality and a narration story. Abandoning the original idea also allowed for expanded game play mechanics to make the game more fun and give the AI something to do other than just batting at the player.

This page is organized into three parts: **Game Design** (the settled design, story and player experience), **Tech Design** (how it gets built — rendering, sound, physics, and translating real Pong hardware into Lua/PICO-8), and **Reference Materials** (historical and hardware source material that feeds the other two sections).

**This page records settled decisions and shipped implementation only.** Build status, open questions, ideas not yet taken and anything superseded live in [GitHub issues](https://github.com/akinlin/Pico_Games/issues) — never here.

> **A note on AI use:** The concept, game design, art, sound, and dialogue for Meta Pong are all created by the author. This wiki's documentation and the game's code are developed with AI assistance.

---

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
- **COM's own displayed name never changes**, and it is displayed: from Anger onward the screen carries `COM` above COM's paddle and the assigned nickname above the player's. Both labels appear together or not at all — Denial shows neither, which preserves the reveal.
- All of COM's dialogue is author-written, not AI-generated — the [Dialogue Trigger Catalog](#dialogue-trigger-catalog) defines *where* dialogue slots live, not their content.

### Stages: The Five Acts

**Design principles governing every stage:**

- Stage identity is communicated entirely through tone, palette, dialogue, and mechanics — never an on-screen label declaring the stage name.
- Engine code footprint is a standing priority: the cart has a hard ceiling of **65,535 characters**, shared between engine code and every line COM speaks, so a design choice that reduces engine/gameplay complexity buys dialogue. (Bargaining is a deliberate exception — see below.)
- Progress persists across sessions: the player's highest-completed act, and (after winning) their custom name, are saved via a small amount of persistent storage, so play can resume later rather than always restarting from Denial. (See Tech Design → [Architecture](#architecture).)

#### How COM plays — fairness as a story mechanic

**COM holds one skill level for the whole game** — competitive but not perfect. He does not adjust to the score, and no act makes him sharper or weaker than another.

What varies is his **whiff rate**, and that is where the arc lives. Through Denial, Anger, Bargaining and Depression he throws roughly one approach in twenty — misjudging the ball and swinging wide. The mistake is decided when the ball turns toward him and held for that whole approach, so it reads as a misjudgement rather than a stutter. It is his only concession, and the player's most reliable way to score.

**In Acceptance he stops.** `ai_whiff` is zero, COM makes no mistakes at all, and the last act is the only one the player has to win outright. The player will likely never name it, but the ending plays fair in fact rather than only in dialogue — and it plays *better*: with nobody throwing points away, Acceptance has the longest rallies in the game.

**The player's paddle is forgiving in three ways COM's is not, and none of them are visible.** It is two pixels taller than it looks, it collides two pixels beyond each end of *that*, and it still connects with a ball it sweeps onto just after that ball has slipped past it. Both paddles draw as the same 6 px sprite. Volleys last longer, which is the point: the player is reading the console while playing, and rallies are what give the dialogue room. A ball caught by the invisible extension returns as a rim hit, since return angle is still read off the visible face. Both are per-side settings, both are zero for COM, and the details are in Tech Design → [Paddle response](#paddle-response).

#### Player controls

The player's paddle is moved with the up/down buttons and **accelerates while held**, easing in from rest toward a maximum speed rather than snapping to full speed instantly.

This is a deliberate divergence from the original machine, which used an analog knob — absolute position, instantaneous, no inertia at all. Reproducing that faithfully on PICO-8 would require mouse input, which is unavailable on handhelds and flags a warning on the BBS. Momentum-based buttons give a closer *felt* approximation of a physical control than fixed-speed buttons do, and cost nothing in cart space that would otherwise go to dialogue. The shipped values and the two ratios that govern how they feel are in Tech Design → [Paddle response](#paddle-response).

#### Boot, attract and the opening reveal

**Cold boot — once per launch.** The screen is the host machine's PICO-8 console and nothing else. `pico-8 cli` and `(c) lexaloffle games llp` appear instantly, because they are output rather than typing. Then `> load pong.p8` and `> run` type themselves out. **The playfield appears only after `> run` completes.** The console then prints `> press any button`.

The player is booting a fictional machine and starting the Pong cart on it. Everything the band does follows from that — see [The Console](#the-console).

**Attract.** A classic 1972-style attract screen: the ball bounces freely off all four walls, the net is drawn, the previous match's score remains on screen (0–0 on a cold boot), the paddles are hidden, and all sound is muted. A returning player's completion badge shows at center-top if they have finished the game and entered a name.

**Any button starts play.** `> run game` types, and the machine sets up what looks like a standard 2-player match — but **the second paddle is unmanned and never moves.** The player scores freely against an opponent that isn't there, and nothing acknowledges that this is unusual.

This opening stretch has **no dialogue** (gameplay sound effects play as normal). **The score counts normally** — COM's paddle is dead, but a ball the player misses still exits their side and still scores for COM. Losing the act outright during the Intro is possible, if unlikely; the resolution is held until the Intro closes so the reveal is never cut off mid-sentence. When the player's own score reaches **2**, COM makes contact for the first time over the console.

The conversation is entirely one-sided — no player response mechanism exists. The player goes on playing the dead paddle throughout it, and goes on scoring. **COM takes control of the second paddle when the sequence closes** — the paddle simply starts moving, with no announcement.

**The score is not reset.** Whatever both sides ran up during the Intro stands, and COM opens Denial by spotting the player the points they carried in. Usually that means the player starts ahead; if they missed enough that COM is level or ahead, that stands too. There is no ceiling on it: **the Intro's length is the only thing that sets the size of the spot**, which makes line count the tuning knob and deliberately shortens the replica match that follows. Past about ten the act resolves on the first counted point.

**The Intro plays once per run.** Losing Denial and starting again loads Denial directly — COM's paddle is live from the first serve, the match starts 0–0, and there is no spot.

#### Winning and losing an act

**A win reads as one continuous session.** COM gets the last word, the checkpoint is written, and the next act loads directly. The console does not come back and the player is never returned to attract — COM stays at the machine.

**A loss hands the machine back.** COM's closing line plays, the band clears, and `> run attract` types **while the act's palette is still in force** — COM set it and has stepped away, so the console comes back up still wearing his colors. The palette reverts to Denial's black and white as attract loads. COM has gone quiet and is waiting for the player to come back. Pressing start resumes the **same** act with fresh dialogue.

The asymmetry is the point: winning is continuous, losing is COM leaving the room.

#### Finishing the game

Winning Acceptance triggers name entry. On confirmation the band clears, the console prints `> congrats <nickname>`, then `> run attract` types, and attract loads. This runs in Acceptance's palette, since the transition happens before the revert — the same rule as any other stage ending.

The completion checkpoint records the game as finished. Pressing start from then on begins a fresh run at Denial, with the completion badge remaining on the attract screen permanently. **The custom name replaces every AI-assigned nickname on those replays**, not only Acceptance's own PLR.

#### Five-Act Table

| Act | Gameplay identity | Nickname | Transition trigger |
|---|---|---|---|
| **Denial** | Exact arcade replica after the opening reveal: 8-zone paddle returning 7 distinct angles, three-tier speed-up at the 4th and 12th volley, race to 11 — opened by COM spotting the player the points they carried out of the Intro. | *(none — matches original hardware)* | Player wins → Anger. COM wins → back to attract, same act resumes without the Intro. |
| **Anger** | Shared "intercept incoming ball(s)" microgame across three escalating tests (1 ball → 3 staggered balls → 40-ball swarm), reconfigured rather than rebuilt each time. **44 balls, 44 points, no race** — every ball is thrown, then the higher score wins; a tie goes to COM. | DUM | Player wins → Bargaining. COM wins → full 3-test sequence restarts. |
| **Bargaining** | Player makes 3 pre-match choices (paddle-position select + button confirm), then plays to 11 under the chosen rules (the third choice replaces race-to-11 with either sudden death or a two-minute clock). Needs the most custom code of any act. | SKR | Player wins → Depression. COM wins → redo choices. |
| **Depression** | Deliberately player-favoring: first to 5 wins for the player, first to 11 for COM (asymmetric). Ball randomly uses one of two easy-to-hit behaviors per serve. | WHR | Player reaches 5 → COM's realization dialogue plays (gameplay continues scorelessly in background) → Acceptance. COM reaches 11 first → loop. |
| **Acceptance** | Played straight — fair race to 11, no modifiers, minimal dialogue. | PLR *(until win)* | Player wins → creates custom name (becomes permanent completion badge). COM wins → loop. |

Every loop above routes through attract, per [Winning and losing an act](#winning-and-losing-an-act).

#### Denial

**Opening sequence** — see [Boot, attract and the opening reveal](#boot-attract-and-the-opening-reveal).

**Level config**

- Palette: the machine's own — BG black (`0`), paddles, ball and score all white (`7`). Denial takes no override; it is what the console boots into.
- Gameplay: exact 1972 replica ruleset — full standard match, race to 11. Return angle is determined solely by which of the paddle's **eight zones** the ball strikes and which of the three speed tiers the rally has reached, giving **seven distinct return velocities** with a flat horizontal band two zones wide at the paddle's center. There is no spin and no other modifier.
- **The starting score is the spot.** Reached from the Intro, the match opens on whatever both sides carried out of it rather than 0–0; reached as a rematch after a loss, it opens 0–0. COM's win threshold is 11 either way, so the spot is the whole of the shortening.
- Nickname UI: absent — matches the original hardware (no name display existed), reinforcing that nothing seems unusual yet.

**Dialogue**

- Fully one-sided — no player response mechanism exists at all in this act.
- COM may pose rhetorical questions but always assumes an answer and continues his own train of thought.
- Content direction: see COM's Arc, above.

**Sequence triggers / outcomes**

- COM wins the match → thanks the player, offers to play again ("nothing else to do") → back to attract; start resumes Denial **without the Intro**, at 0–0 against a live COM.
- Player wins the match → COM gets upset → transitions to Anger. This is the first act win, and the first thing written to the persistent checkpoint.

**Win/lose criteria** — standard first-to-11, per replica rules.

#### Anger

**Level config**

- Palette (switches immediately after Denial's final dialogue trigger): BG red (`8`), both paddles orange (`9`), ball white (`7`), score/names yellow (`10`).
- Nickname this act: **DUM**.
- Paddle speed increased vs. Denial, on both sides. Balls are **pinned to speed tier 3** rather than climbing through the rally tiers — COM is throwing his fastest shots from the first frame. A ball crosses the field in about one second.
- **Balls are launched, not served.** They enter at COM's paddle face travelling right, at a vertical velocity drawn from the same eight-zone table the rest of the game uses, so the angles stay on-model. The net plays no part; nothing is ever served from the middle of the field.
- **Scoring model is intercept, not rally:** a paddle contact immediately resolves the point rather than continuing a volley. The ball **rebounds and flies back out of the field** rather than vanishing — the point is already scored, so it can never score again, but the hit stays visible. **COM's paddle does not collide in this act:** he is a launcher with a paddle sprite, not a player, and there is no rally for a rebound to sustain.
- **COM aims before he throws.** His paddle crosses to the height he is about to throw from, dithers up and down a few times, holds a beat, then releases. The whole wind-up is on the single and three-ball tests only. During the swarm he settles at center and throws without aiming, because he cannot be everywhere.
- The per-test knob set is the same each time: **how many balls, how many per burst, and how far apart** — one launcher reconfigured, not three mechanics.
- Nickname UI present, upper-left (COM) / upper-right (player) corners — each label sits above its own paddle.

**Narrative framing** — see COM's Arc, above (proving superiority through power).

**Three tests (same shared "intercept incoming ball(s)" mechanic, reconfigured each time — deliberate choice to reduce code complexity/footprint):**

1. **Test 1 — single fastball:** one high-speed ball from COM's paddle. Block = point for player; miss = point for COM. **1 point.** Proceeds to Test 2 either way, but which of two result Sections plays depends on who took it.
2. **Test 2 — three-ball volley:** three balls from COM's paddle at varied heights, each launch offset by a second or so. Each block/miss = 1 point. **3 points.** Three rather than two so the result cannot be a draw — the majority decides which result Section plays. Proceeds to Test 3 either way.
3. **Test 3 — the swarm:** **40 balls** thrown as five bursts of eight. Every ball in a burst leaves at the same height and on the same angle, so the burst **holds formation across the whole field** and arrives as a tight train the player can meet with a single well-chosen position. Between bursts there is about a second to read the next one and move. **40 points**, all of them thrown; the act does not end early. Runs about nine seconds with up to sixteen balls on screen. COM does not aim these — he settles at center and throws.

**Sequence triggers / outcomes**

- COM finishes ahead → offers a rematch → back to attract; start restarts the entire three-test sequence from Test 1, opening rant included.
- Player finishes ahead → transitions to Bargaining.

**Win/lose criteria** — **44 balls, 44 points, no race.** Every ball resolves to exactly one point for exactly one side, and the act is decided only when the last swarm ball resolves. The higher score wins. **A tie goes to COM** — the player has to outscore him, not match him, which means clearing more than half of everything thrown.

**Formation is what makes the swarm winnable, and it is the only thing that does.** Balls arriving at different heights can only ever yield one interception between them no matter how many there are — so a scattered swarm cannot be rescued by widening the gap or lengthening the paddle, and measurably neither changes the outcome at all. Giving every ball in a burst the same height *and the same angle* keeps it together for the entire crossing, wall bounces included, and turns the burst into something a single good position answers in full.

That makes the swarm **all-or-nothing per burst**: read where it is going, get there, and take all eight; misread it and take none. The score moves in steps rather than a trickle, and the act rewards positioning rather than reaction speed — which is the right skill to ask for while the player is also reading the console. It also sets an honest floor, since a paddle left parked still catches whichever bursts happen to come to it, and the tie rule means that is not enough to win.

#### Bargaining

**Level config**

- Palette: BG green (`3`), both paddles yellow (`10`), score/nickname bright green (`11`), ball white (`7`).
- Nickname this act: **SKR**.
- A head start selected below changes the score only. COM's skill is fixed and does not respond to it.
- A longer paddle does **not** cost travel. The dead zone at each end is its own axis, so the long paddle covers the same band of field as the default one.

**Highest code cost of any act:** unlike Denial and Anger, Bargaining carries a pre-match choice system that exists nowhere else in the game. This is a deliberate exception to the engine-footprint priority.

**Pre-match choice sequence** — three sequential selections. The two options are drawn on opposite halves of the playfield; the player moves their paddle up or down to highlight one and presses a button to confirm. The three choice pairs are fixed.

1. **Favors player:** longer player paddle — 16 px collidable behind 14 drawn, against a 6 px default sprite, and the one paddle advantage in the game that is meant to be seen — *or* slower COM paddle, cut to 1 px per frame against his 2.5 default, which is slower than the ball crosses the field at the two faster tiers.
2. **Favors COM:** COM's points count as 3 each, *or* player spots COM a 5-point head start.
3. **Match length:** sudden death — **whoever scores the next point wins**, which erases whatever COM was given in choice 2 — *or* a **two-minute clock**, after which whoever leads takes the act and a tie goes to COM. The clock is the option that leaves choice 2 meaning something, so the pair is a real fork: stake everything on one point, or play out a deficit.

**Sequence triggers / outcomes**

- Match plays to 11 under the selected rules (choice 3 replaces race-to-11 with sudden death or a two-minute clock).
- COM wins → back to attract; start returns to the three-choice screen.
- Player wins → transitions to Depression.

**Win/lose criteria** — race to 11 by default, modified by the selected choices.

*Cut at M14:* choice 3's second option was originally "COM serves every point," forcing every serve toward the player and overriding the hardware rule that the ball goes to whoever missed. It was removed because it is a penalty rather than a bargain — no reasonable player wants a serve disadvantage for its own sake — and because it left choice 2 inert under either option. The two-minute clock replaced it, and the `com_serves_every_point` axis was deleted with it.

#### Depression

**Level config**

- Palette: BG dark blue (`1`), both paddles gray (`5`), score/nickname light blue (`12`), ball white (`7`) — the act is designed to be the easiest to score in, so the ball stays maximally legible.
- Nickname this act: **WHR**.
- Ball behavior — deliberately tilted to make scoring easy for the player. Two mechanics are in play: (a) the ball approaches very slowly then rebounds fast off the player's paddle; (b) the ball actively seeks/homes toward the player's paddle. **Each new serve randomly selects one** and keeps it until the next serve.

**Narrative framing** — see COM's Arc, above (COM stops caring, confirms his fear of deserving to be shelved).

**Sequence triggers / outcomes**

- Player win threshold: **5 points** (a deliberate "gimme," per COM's own dialogue).
- COM win threshold: **11 points** (asymmetric, favors the player by design).
- Once the player hits 5, COM's realization dialogue sequence starts in the console. Gameplay keeps running in the background (ball moves, player still plays) — but COM doesn't control his paddle, and scoring is disabled until that dialogue sequence finishes, at which point the act transitions to Acceptance. With scoring off, a ball that exits either side simply re-serves under the normal serve rules, so the rally never stops.
- COM reaches 11 before the player reaches 5 → back to attract; start resumes Depression.

**Win/lose criteria** — player: first to 5. COM: first to 11. Explicitly asymmetric.

#### Acceptance

**Level config**

- Palette: BG gray (`5`), both paddles light gray (`6`), score orange (`9`), ball white (`7`). Nickname text also orange, same as score.
- Nickname during play (before the win/custom-name moment): **PLR**.

**Narrative framing** — see COM's Arc and Resolution, above.

**Sequence triggers / outcomes**

- Gameplay: played straight — fair race to 11, no modifiers, minimal dialogue (lowest dialogue density of any act).
- **`ai_whiff = 0`.** COM concedes nothing. Every other act gives the player roughly one free approach in twenty; this one gives none, and it is the mechanical half of the ending. See [How COM plays](#how-com-plays--fairness-as-a-story-mechanic).
- Player wins → creates a custom nickname (replacing every AI-assigned one, including this act's own "PLR"), permanently shown atop the attract screen as a completion badge — name only, no numeric score.
- Player loses → back to attract, same as every other act.

**Win/lose criteria** — standard race to 11, no modifiers.

### The Console

**The terminal band is the host machine's console, not part of Pong.** The player boots into a fictional machine's PICO-8 console, and the Pong cart is a program running on it. This is the governing decision and everything below follows from it.

The console occupies a permanent 32-pixel band along the bottom of the screen, below the playfield. Because it sits beneath the playfield rather than over it, gameplay is never occluded and no transparency is needed. It is **always open** — there is no slide, no open/close animation and no empty state. Text reveals letter-by-letter with a blinking cursor and scrolls upward as a rolling scrollback.

#### Two voices

| | `console` | `com` |
|---|---|---|
| Prefix | `>` , authored into the line | none |
| Color | green at attract; the act's text color inside a stage | the act's text color |
| Speaks | boot, the attract prompt, stage end, the completion beat | Denial onward |

Voice is a first-class parameter and each retained scrollback row stores its own, so a third voice is a data change rather than a code change. Today **only COM speaks during an act** and the console is bookends — but keeping mid-act console lines *possible* is a deliberate requirement, not an accident.

**The `>` prompt marks the console addressing the player, not a command being typed.** `> congrats <name>` is not a command and still carries it. The only console lines without a `>` are the two startup banner lines, which are the machine booting rather than the console speaking to anyone.

**A blank line separates the two voices.** An empty row is pushed whenever the voice changes and the band already has content, so console output and COM's speech read as distinct blocks rather than one stream. This costs one of the five rows whenever both voices are on screen, accepted deliberately for the separation.

#### The command fiction

`run` (bare) is the real PICO-8 command that starts the cart. `run attract` and `run game` are the cart's own internal commands. Two nested layers of the same fiction, deliberately indistinguishable to the player. The boot banner omits a version number on purpose, so the cart doesn't date itself against future PICO-8 releases.

| Sequence | Lines |
|---|---|
| Cold boot | `pico-8 cli` (instant) · `(c) lexaloffle games llp` (instant) · `> load pong.p8` · `> run` |
| Attract prompt | `> press any button` |
| Starting an act | `> run game` |
| Stage end / loss | `> run attract` |
| Completion | `> congrats <nickname>` · `> run attract` |

#### Scrollback

Scrollback is continuous and **clears exactly once per loop: at stage end**, immediately before `> run attract`. Not between Sections, and not on entering attract — so `> press any button` and `> run game` persist into the act and are pushed out by COM's dialogue rather than wiped.

#### Player input boundary

Fully automatic. There is **no button to advance or skip** dialogue, consistent with COM's conversation being one-sided. Bargaining's paddle-position choice system is a gameplay mechanic, not an exception to this.

### Dialogue Trigger Catalog

**Model:** Stage (whole act) → Section (one continuous run of lines, entered by a trigger) → Line (single output line). Stage-level triggers open Sections; Section-level triggers advance Lines. Every trigger is either **Timed** (Short / Med / Long) or a **Game event** (keyword/phrase description).

A stage may also hold a **pool** — Sections outside the normal flow that fire at random on a recurring timer whenever the stage has nothing else to say. Denial, Bargaining and Acceptance each use one; it is shared machinery, not per-act code. Line content and exact line count are author-written; each entry here defines the trigger framework a Section or Line fires on, not the dialogue itself. Default line-advance (unless a specific beat calls for something else): Timed – Short, i.e. auto-advance shortly after the previous line finishes typing.

**Timing control** for comedic and story pacing: text-reveal speed is a per-act setting; hold duration is per line. Timed holds are counted in frames after the line finishes typing — Short / Med / Long are **0.75 s / 1.5 s / 3 s**.

**Interruption:** a Section can be switched mid-print by a game event. The partial line is pushed into scrollback and the new content starts printing immediately, in the same continuously-open window.

**Endings cannot be walked into.** Win and lose Sections sit outside the normal flow and are reachable only when the match resolves.

#### Stage-by-stage triggers

**Stage: Intro (pre-Denial reveal)**

*Section 1 — First Contact*

- Open trigger: Game event — "player's score reaches 2 in the opening match, played against an unmanned paddle"
- Lines: author-written; default line-advance trigger (Timed – Short) applies unless a specific line needs a called-out beat. The player keeps playing and keeps scoring for the whole Section, and **the line count is what sets the size of the spot** — this Section is the tuning knob for how short the Denial match that follows is.
- Close trigger: Timed – Med (a beat after the last line finishes, giving the moment room to land)
- **Close effect:** COM assumes control of the second paddle, with no announcement, and the counted Denial match begins. The score is **not** reset — both sides keep what the Intro left them, and that is the spot Denial's lead-in Section talks about.
- Plays **once per run.** A Denial rematch after a loss loads Denial's stage directly.

**Stage: Denial (main match, opened by the Intro's spot or at 0–0 on a rematch)**

- **Lead-in:** Game event — "Denial's stage opens from the Intro." Single fixed Section, no variants. COM is now at the paddle, spots the player the points they carried in, and sets the tone for how good he thinks he is. **Skipped on a rematch**, which has no Intro and therefore no spot to explain.

Score-checkpoint Sections — each fires once, on whichever side reaches it first, and plays the **same Section either way**. A checkpoint at or below the starting score is treated as already fired: the player cannot be told they have "reached" a number they opened above.

- **Checkpoint 7:** Game event — "first side reaches 7 points."
- **Checkpoint 10:** Game event — "first side reaches 10 points."
- **Checkpoint 11 (stage-ending):** Game event — "first side reaches 11 points." Two variants, because the outcomes differ:
  - Player reaches 11 first → win beat, stage ends, transitions to Anger.
  - COM reaches 11 first → win beat (thanks player, offers rematch), stage ends, returns to attract.

Timed non-sequitur pool (fills the gaps between score checkpoints):

- Trigger: a fresh random gap between **4× and 10× Timed – Med** (6–15 s) is drawn after each firing, so the rhythm never settles into a beat. Recurring throughout the match, independent of score; a score checkpoint firing resets it.
- **A blank row is pushed ahead of each firing**, separating the thought from whatever preceded it.
- Each firing randomly selects one Section from an author-written pool, never repeating the entry that fired immediately before it. Content is boastful facts and asides continuing COM's denial-of-his-own-insecurities throughline — he has been in the circuitry since 1972 and would like the player to know it. The pool exists so loop-replays don't feel identical.
- Interrupt behavior: if a non-sequitur Section is actively printing when a score checkpoint fires, it simply stops printing mid-output and the score-checkpoint Section starts printing in its place.

**Stage: Anger**

Fully event-driven, linear sequence — one Section per beat of the test progression. Three of the seven have two variants, and the first two pairs **converge**: whichever plays, the next setup Section follows it.

1. **Section: Intro** — Open trigger: Game event — "Anger stage begins" (transition from Denial). COM accuses the player of cheating, explains that he controls everything on this machine, and promises to make them pay for upstaging him. Reveals the player's new nickname (DUM).
2. **Section: Test 1 setup** — Open trigger: Game event — "Intro closes." Explains the act's rules: balls will be thrown at the player; hit one and they score, miss it and COM does. **Gates Test 1's launch.**
3. **Section: Test 1 result** — Open trigger: Game event — "Test 1's ball resolves." **Two variants** — player took the point / COM took it. Both converge on Section 4.
4. **Section: Test 2 setup** — Open trigger: Game event — "Test 1's result Section closes." COM announces he is ramping up. **Gates Test 2's three launches.**
5. **Section: Test 2 result** — Open trigger: Game event — "all three of Test 2's balls resolve." **Two variants**, on who took the **majority of the three**; a draw is impossible, which is why there are three balls and not two. Both converge on Section 6.
6. **Section: Test 3 setup (the swarm)** — Open trigger: Game event — "Test 2's result Section closes." Describes the swarm and tells the player to block them or fail. **Gates the 40 launches.**
7. **Section: Resolution** — Open trigger: Game event — "the last swarm ball resolves." Two variants:
   - COM finishes ahead, or level → COM-wins message → back to attract; the full 3-test sequence restarts on return.
   - Player finishes ahead → player-wins message → transitions to Bargaining.

Gating behavior: **every** Section in this stage gates. The stage never advances on a timer between beats — a Section plays out, then parks silently, and only a game event moves it on. That is what guarantees Test 1's "catch this fastball" instruction fully lands before the ball actually fires. This is the opposite of Denial's continuous-background pattern, where the dialogue runs underneath a live match and never gates anything.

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

- Open trigger: Game event — "score reaches 11, or the deciding point is scored under sudden death, or the two-minute clock expires." Two variants:
  - Player wins → win message → transitions to Depression.
  - COM wins → COM-wins message → back to attract; the three choices are redone on return.

**Stage: Depression**

Simplest structure yet — one continuous Section, interrupted by either of two score triggers:

1. **Section: Intro** — Open trigger: Game event — "Depression stage begins" (transition from Bargaining).
2. **Section: Rambling** — Open trigger: Game event — "Intro closes." A single ongoing rambling Section (matches COM's despair/stopped-caring tone) that continues indefinitely until interrupted by one of:
   - Game event — "player reaches 5 points" → interrupts the rambling, switches to the realization/win Section (gameplay continues scorelessly in the background per the earlier Depression decision) → transitions to Acceptance once that Section finishes.
   - Game event — "COM reaches 11 points" → interrupts the rambling, switches to the COM-win Section → back to attract once that Section finishes.

**Stage: Acceptance**

1. **Section: Intro** — Open trigger: Game event — "Acceptance stage begins" (transition from Depression). COM's realization of his true purpose.
2. **Timed non-sequitur pool** — a few light non-sequiturs on timers: Timed – Med, recurring, randomly selects from an author-written pool of light-toned lines (fitting the resolved, genuine tone — no boasting, no despair).
3. **Resolution — player reaches 11:** win Section plays → player-name-entry UI triggers (the custom nickname) → the console completion beat → attract screen with the badge now showing the player's custom name.
4. **Resolution — COM reaches 11:** COM-win dialogue plays → back to attract.

---

## Tech Design

*Tech Design describes how the game gets built to match Game Design — rendering/visuals, sound, physics, and translating the real Pong hardware behavior into Lua/PICO-8. Game Design is the source of truth: implementation details here never originate a design change; if something here implies one, it gets resolved in Game Design first.*

### Overview

- **Platform:** PICO-8 **0.2.7** (cart format `version 43`). There is no 0.2.8 — do not target past 0.2.7
- **Language:** Lua
- **Frame rate:** 60 fps (`_update60`) — matches the original machine's 60.05 Hz non-interlaced field rate, and the entire velocity model below is expressed in units per 60 Hz frame. There is no delta time anywhere; velocities are applied once per frame, full stop
- **Repository:** [pong.p8](https://github.com/akinlin/Pico_Games/blob/master/pong.p8)

The cart is two small games running side by side, coordinated by a thin state-machine layer:

| System | Responsibility | Key objects |
|---|---|---|
| Pong engine | Arcade ball/paddle/wall physics, AI difficulty | `pong`, `wall`, `balls[]`, `AI_LEVELS` |
| Narrative engine | Console dialogue driving COM's five-act arc | `stage`, `section`, `line`, `term` |
| Orchestration | Owns the top-level screen, coordinates the two per act | `game_manager`, `level` |

**The cart carries no comments.** Comments are free against the token budget but count in full against the 65,535 characters, which is the budget shared with dialogue — they cost 5,871 characters (9% of the total) before being stripped. Rationale belongs here, in `CLAUDE.md`, or in the commit message.

### Playfield & geometry

The original playfield is **375 clocks × 246 scanlines displayed at 4:3** — the pixels are not square, one scanline being 1.143× taller than one clock is wide. Mapping that onto a square 128×128 area would change every return angle and invalidate the velocity model.

The screen is therefore split:

| Region | Rows | Purpose |
|---|---|---|
| Playfield | 0–95 | 128×96 — exactly 4:3, so the original angle set is preserved |
| Console band | 96–127 | 32 rows, permanent home for the console |

Scale factors: **0.3413 px per horizontal clock**, **0.3902 px per scanline**. Their ratio is 1.143, which is precisely the pixel-aspect correction — so angles carry over exactly.

| Element | Original | Meta Pong |
|---|---|---|
| Paddle height | 15 scanlines | **6 px** |
| Paddle width | 4 clocks | **1 px** |
| Ball | 4 clocks × 4 lines | **2 × 2 px** (radius 1) |
| Net | 1 clock wide, 4 on / 4 off | 1 px wide, 2 on / 2 off |
| Net position | H=256 | **x = 64** |
| Player 1 (COM) paddle | H=128 | **x = 20** |
| Player 2 (human) paddle | H=384 | **x = 108** |
| Paddle separation | 256 clocks | **88 px** |

Paddle height and the positional values above follow the scale factors directly. Ball, net and paddle *width* are rounded up to the minimum legible size — strict scaling would put them below one pixel — so those three are deliberate departures rather than derived values. Ball size in particular has no effect on the angle model, which depends only on contact position and rally tier.

The original picture sits slightly left of true center (visual center H≈267 against a net at H=256) — a documented hardware defect. Meta Pong centers the net properly and places the paddles symmetrically about it, at 44 px either side.

**Paddle travel limits.** The original paddles cannot reach the extreme top or bottom of the field. The gap size is not documented in any surviving source, so Meta Pong uses **one paddle height (6 px) of dead zone at each end**: paddle top-edge `y` ranges from 6 to 84. These derive from the paddle's own height (`miny = h`, `maxy = 96 − 2h`), so an act that lengthens a paddle also narrows its travel.

**Fixed-point positions are mandatory.** At this scale the ball moves **sub-pixel** on most frames (see the speed table below). Ball position is stored as a fractional value — PICO-8 numbers are natively 16.16 fixed point, so this is free — and rounded only at draw time. Integer pixel steps cannot reproduce the angle set.

**Two conventions that were off-by-one traps and are now uniform:**

- **A wall's logical size is its drawn size.** `create_wall()` draws `rectfill(x, y, x+width-1, y+height-1)` and collision reads the same `width`/`height`, so paddles carry a real `1 × 6`. Under an inclusive draw the paddle's collidable face is 5 units against a 6 px sprite, giving it an overhang above its top edge and none below — the top rim then returns steep-up far more often than the bottom rim returns steep-down.
- **`ball.x` / `ball.y` are the ball's center** — in collision, in drawing and in zone selection alike. The field bounds are placed so the ball's *edge* lands flush on rows 0 and 95: top wall at `y = -3`, bottom wall at `y = 96`.

### Architecture

**The object model.** Every object the cart instantiates, and what owns what:

```mermaid
classDiagram

class game_manager {
  +state = attract or level
  +levels = the five acts
  +level_index = 1..5
  +resolving
  +booting
  +input_lock
  +change_state(s)
  +start_level()
  +update()
  +check_result()
  +resolve(w)
  +to_attract()
  +draw()
}

class level {
  +stage = the one running now
  +main = the act's own stage
  +pre = optional pre-stage, Denial's Intro
  +pong
  +textbox = the term
  +load()
  +update()
  +draw()
}

class pong {
  +cfg
  +attract
  +winner = 0 none, 1 com, 2 player
  +pending = ball awaiting an intercept score
  +configure(cfg)
  +start_match()
  +set_attract(on)
  +update_game_state()
  +update_ball(b)
  +update_serve(b)
  +launch(y)
  +score_point(b, who)
  +check_win()
  +run_ai(b)
  +predict(b)
  +speed_tier(hits)
  +ai_level()
  +contact_zone(cy, py)$
  +ball_intercept(ball, wall, nx, ny)$
  +intercept(x1, y1, x2, y2, x3, y3, x4, y4, d)$
  +draw_board()$
  +draw_balls()$
}

class cfg {
  +paddle_height, paddle_dead, paddle_pad, paddle_catch
  +paddle_accel, paddle_max_speed
  +ball_count, ball_mode, ball_mode_pool
  +speed_tier_pin
  +win_score, sudden_death, time_limit
  +scoring_model, scoring_enabled
  +score_multiplier_com, initial_score_com
  +serve_random, serve_model
  +ai_enabled, ai_whiff
  +palette, phosphor_mode, nickname
  +cli_rate
}

class wall {
  +x, y, width, height
  +color, visible
  +collsion
  +collsionpt
  +drawf(a)
}

class paddle {
  +side = 1 com, 2 player
  +dir, v
  +miny, maxy
  +prediction = com only
}

class ball {
  +x, y = center, fixed point
  +dx, dy
  +radius = 1
  +hits = 0..12
  +serving = frames left
  +mode = replica, slow_fast, homing
}

class hud {
  +p1_score, p2_score
  +p1_x = 42, p2_x = 87, inner edges
  +nick
}

class net {
  +x = 64
  +drawnet()
}

class AI_LEVELS {
  +17 tiers, 9 = evenly matched
  +1 = frames before re-predicting
  +2 = aim error in pixels
}

class stage {
  +title
  +sections
  +index, li, t, said
  +flow_end, complete, stop_at_end
  +win_section = branch index, player won
  +lose_section = branch index, com won
  +on_complete
  +section(lines)
  +branch(lines)
  +goto_section(i)
  +advance()
  +finish()
  +reset()
  +resolve(w)
  +update(tb)
  +init() per act hook
  +machine() per act hook
}

class section {
  +lines
}

class line {
  +text
  +dur = 45, 90 or 180 frames
}

class term {
  +x = 0, y = 96
  +rows, vo = four scrollback rows
  +queue, src, cur, i, t
  +v = V_COM or V_CLI
  +rate = frames per character
  +say(s, v, instant)
  +clear()
  +push(row, v)
  +update()
  +draw()
  +done()
}

class cli {
  +s = active script
  +i, t, cb
  +cli_run(s, cb)$
  +cli_busy()$
  +cli_update()$
}

class nament {
  +active
  +idx = three alphabet indices
  +cur = 1..3
  +start()
  +update()
  +draw()
}

class crt {
  +phase, st = scanline crawl
  +ty, tw = tear position and wait
  +phos = phosphor on
  +cpu = debug readout
  +set_palette(n)$
  +set_scanlines()$
  +update_crt()$
  +apply_tear()$
}

class timers {
  +add_timer(d, e)$
  +update_timers()$
}

class cartdata {
  +cd_init()$
  +cd_checkpoint()$
  +cd_save_checkpoint(n)$
  +cd_name()$
  +cd_save_name(a, b, c)$
  +cd_reset()$
}

game_manager "1" o-- "5" level : levels, chosen by level_index
game_manager ..> cartdata : writes the checkpoint on a win
game_manager ..> cli : boot, attract and start scripts
game_manager ..> nament : starts it after Acceptance
game_manager ..> timers

level --> stage : from stages[n], reset on load
level --> pong : the one shared engine
level --> term : the one shared console
level ..> cfg : applies ACT_CONFIGS at level_index

pong *-- cfg
pong *-- "1..n" ball
pong *-- "6" wall : walls
pong *-- hud
pong *-- net
pong ..> AI_LEVELS : ai_level() picks a tier
wall <|-- paddle : player1, player2

stage "1" *-- "1..n" section
section "1" *-- "1..n" line
stage ..> term : speaks in V_COM
cli ..> term : types in V_CLI
nament ..> cartdata : saves the name
nament ..> cli : runs the completion beat
```

Five relationships the diagram exists to settle, because they are the ones that get
misremembered:

- **`level` owns both a `pong` and a `stage`, and runs them concurrently.** The stage is not
  a child of the engine — `level:update()` ticks the stage, then the match.
- **One `pong` and one `term` serve every act.** `_init()` builds a single engine and a
  single console and hands the same pair to all five `level`s. What varies per act is the
  config pushed through `pong:configure()` on load, not the instance. A level owns its stage
  outright and shares the engine.
- **The config is a flat axis table, not a class hierarchy** — `DEFAULT_CFG` merged with
  `ACT_CONFIGS[n]`. There are no per-act engine subclasses, and adding one is the failure
  this model exists to prevent.
- **Denial's `level` owns two stages.** The Intro plays first and is swapped out when its
  close trigger fires.
- **`win_section` and `lose_section` hold section *indices*** returned by `branch()`, not
  section objects — and `win_section` means the **player** won.

The engine's working data — `walls`, `balls`, `net`, `hud`, `player1`, `player2` — lives in
globals created by `pong:init_*`, not as fields on the instance; only `cfg` and the current
match's flags are carried on `pong` itself. Likewise `gm.level` is a metatable alias for
`gm.levels[gm.level_index]`, not a stored field.

**Top-level states — there are two, and only two:**

| State | Entered from | Behavior | Exits to |
|---|---|---|---|
| `attract` | boot (after the console boot sequence); a loss; game completion | Ball bounces off all four walls (two side walls are added to `walls[]` in this state and removed on entering `level`); net drawn; previous match's score retained, 0–0 on cold boot; paddles hidden; sound muted; completion badge shown if a persisted name exists; console shows `> press any button` | Any button press → `> run game` → `level` |
| `level` | `attract` | Runs the current act's `pong` + `stage` concurrently | Act win → advance; act loss → `attract` |

**Resolving a level result:**

| Outcome | `level_index` | Result |
|---|---|---|
| Win, acts 1–4 (Denial–Depression) | `+1` | Checkpoint written; next act's level loads **directly**. No return to the console or to attract |
| Win, act 5 (Acceptance) | → reset to `1` | Checkpoint 5; name entry; console completion beat; `attract` |
| Loss, any act | unchanged | Band clears; `> run attract` types in the act's palette; `attract` loads in Denial's black and white; start resumes the same act with fresh dialogue. Denial resumes **without its Intro** — that pre-stage runs once per run |

On entering `level` from `attract`, `level_index` is set to one past the last **persisted, completed** act (or `1`/Denial with no checkpoint) — returning players resume rather than restarting. A checkpoint of `5` means the game has been completed, and start begins a fresh run at Denial with the badge left in place.

**Per-act configuration.** One Pong engine is parameterized per act rather than forked. Each `level` owns a config applied to its `pong` instance on load; every axis has a default and an act overrides only what differs. Per-side values are two-element tables indexed **1 = COM, 2 = player**, matching the score HUD.

| Axis | Field | Default | Example use |
|---|---|---|---|
| Paddle size | `paddle_height` `{com,player}` — the **collidable** height, and what the eight zones divide | `{6,8}` | The player's paddle is two pixels taller than COM's. Bargaining: 16 if the long paddle is chosen |
| Paddle travel | `paddle_dead` `{com,player}` — pixels of dead zone at each end of the field, which set the paddle's `miny` and `maxy` | `{6,8}` | Derived from paddle height until M14, so a taller paddle silently lost reach at both ends. Separating them lets Bargaining's 16 px paddle keep the default coverage band |
| Paddle sprite | `paddle_draw` `{com,player}` — drawn height, centred on the collidable one | `{6,6}` | The player's advantage is invisible: 8 px of paddle behind a 6 px sprite |
| Paddle reach | `paddle_pad` `{com,player}` — pixels of **invisible** collision added to each end | `{0,2}` | The player's standing advantage; longer rallies leave room for dialogue |
| Late save | `paddle_catch` `{com,player}` — pixels past the face within which a paddle sweeping onto an already-passed ball still takes the hit | `{0,3}` | The player's second advantage; recovers the overlap case segment collision drops |
| Paddle motion | `paddle_accel`, `paddle_max_speed` `{com,player}` | `{0.08,0.3}`, `{2.5,3}` | Anger: faster paddles. Bargaining: COM cut to `0.03`/`1` if the slow-COM choice is taken |
| Ball count | `ball_count` — how many balls the act **opens** with | `1` | Anger: `0`, because its balls arrive by launch rather than existing at match start |
| Ball behavior | `ball_mode` (`replica`/`slow_fast`/`homing`), `ball_mode_pool` | `replica`, none | Depression: pool of both, one drawn per serve |
| Ball speed | `speed_tier_pin` (`0` = climb normally) | `0` | Anger: pinned to tier 3 |
| Win condition | `win_score` `{com,player}`, `sudden_death`, `time_limit` | `{11,11}`, `false`, `0` | Depression: `{11,5}`. Bargaining choice 3 takes one of the two: under `sudden_death` the **scorer of the next point wins** — not whoever then leads, which would make a head start unwinnable — and `time_limit` is frames of match clock, after which the leader takes the act and a tie goes to COM. Anger: `{45,45}` — deliberately unreachable against a 44-point ceiling, because Anger tallies rather than races |
| Scoring | `scoring_model` (`rally`/`intercept`), `score_multiplier_com`, `initial_score_com`, `scoring_enabled` | `rally`, `1`, `0`, `true` | Anger: `intercept` — a paddle contact resolves the point. Bargaining: 3× COM points, or a 5-point head start. Depression: scoring off during the closing dialogue |
| Serve | `serve_random` | `false` | Picks a side per serve instead of sending the ball to whoever missed — the Intro only. `com_serves_every_point` sat here until M14 and was deleted along with Bargaining's serve rule |
| Serve model | `serve_model` (`replica`/`launch`) | `replica` | Anger: `launch` — a scored ball is marked **spent** instead of re-served, so it keeps flying and is removed only when it leaves the field; balls enter only through a launch at COM's paddle face. The launch *schedule* is not an axis: it varies per test rather than per act, so Anger's stage machine owns it |
| AI | `ai_enabled`, `ai_whiff` | `true`, `0.05` | The Intro stage switches it **off** for its own duration and back on at its close — the unmanned opening is the exception, so the default is a live COM. Depression closing: off |
| Rendering | `palette`, `nickname`, `phosphor_mode` | `1`, none, `true` | Per-act colors and labels |
| Console | `cli_rate` — frames per character | `2` (~30 cps) | Per-act reveal speed |

**If an act needs behavior no axis expresses, add an axis — do not special-case the engine.** That rule is the reason there is still one engine.

`initial_score_com` sets the starting score and nothing else. COM's skill does not read the score, so a head start on either side needs no compensating handicap.

**Persistence.** Two values survive across sessions, via `cartdata("metapong_1972_1")`:

| Value | Storage | Written | Read |
|---|---|---|---|
| `furthest_completed_act` | `dset(0, n)` / `dget(0)` — number 0–5, where 5 means the game is finished | on each act win | on load, sets resume `level_index` |
| `completion_name` | 3 bytes at `0x5e04`, written with `poke(0x5e04, a, b, c)` and read with `peek(0x5e04, 3)` | on Acceptance win | on load, drives the badge and replaces every AI-assigned nickname |

`cartdata` provides 64 slots of 4 bytes each (256 bytes total), and each slot holds **one 32-bit 16.16 fixed-point number** — a string cannot be stored directly. The name is therefore stored as **three indices into the game's own alphabet string** (`a`–`z` then `0`–`9`, 36 characters) rather than raw character codes: one byte each, immune to glyph and case handling, and trivially validated on load. Bit-shift packing is not used — `<<16` overflows the 16.16 range.

*This is one of the reasons the cart targets 0.2.7: releases before it had a bug where `dset()` was not flushed when data changed more than once in the last second, which can silently drop these writes.*

**Name entry.** Three characters, button-driven: up/down cycles the current character through the alphabet, left/right moves the cursor, ❎ confirms. `btnp()` auto-repeat timing is tuned via `0x5f5c` (delay, 16) and `0x5f5d` (interval, 5). Three characters matches the length of every AI-assigned nickname (DUM / SKR / WHR / PLR). Keyboard input (`stat(30)`/`stat(31)`) is not used in shipped code: it requires devkit mode, displays a warning banner to BBS players, and does not exist on handheld or mobile targets. Mouse input is excluded for the same reasons.

**Pre-match choice screen.** Bargaining's choice system is the only component in the game that takes structured player input during a match setup, and the largest single piece of act-specific code. It renders two labelled options on opposite halves of the playfield, tracks which is highlighted from the player's paddle position, and commits on button press. It runs inside `level` as a gate ahead of the match rather than as a top-level state, so the console and palette stay live behind it. Each confirmation fires a game event that advances the narrative engine to the next choice Section.

**Score and label display.**

| Element | Placement |
|---|---|
| Score digits | `\^w\^t` — wide + tall, 8 × 12 px, solid, at y = 8. **Not** `\^p` (pinball), which adds stripey mode and renders the digits dotted; the original machine's score is solid block numerals |
| Score positions | `x = 42` and `x = 87` are the field **inner** edges, not left edges. The left score is right-aligned onto its edge so the pair stays symmetric about the net at any digit count |
| Nickname labels | `com` at x = 8, the player's nickname at x = 108, both at y = 1 — above `miny = 6`, so no paddle can reach them. Drawn in `level` only, and only when the act sets a nickname, so Denial shows neither |
| Completion badge | `HIGHSCORE` at y = 2 with the name at y = 9, centered, drawn in `attract` only |

Scores are owned by the `pong` instance and persist through `attract`, where they show the previous match's result.

### The Pong Engine

#### Ball motion and the velocity model

Vertical and horizontal velocity come from two completely independent sources, exactly as in the original hardware. This is what produces the machine's characteristic 42 distinct velocity vectors:

**7 vertical states × 3 horizontal speed tiers × 2 horizontal directions = 42**

**Horizontal speed** is set by a rally hit counter with three discrete tiers. There is no continuous acceleration.

| Rally hit count | Tier | Derived from hardware | Shipped (× 1.4) | Cross-court |
|---|---|---|---|---|
| < 6 | 1 | 0.341 px/frame | **0.477** | 3.07 s |
| 6–15 | 2 | 0.683 px/frame | **0.956** | 1.53 s |
| ≥ 16 | 3 | 1.024 px/frame | **1.434** | 1.02 s |

The counter saturates at 16 and resets to tier 1 whenever a point is scored or a new match begins. **Cross-court is the 88 px paddle-to-paddle separation, not the 128 px screen width** — timing wall-to-wall gives roughly 1.45× those figures and will look like a failure on correct code.

**The thresholds are 6 and 16 volleys, where the hardware used 4 and 12.** The cross-court column is the reading budget: against roughly 13 frames of human reaction plus 35 for the paddle to cross the field, tier 3's 61 frames leave a margin of 1.2× and sit at the edge of playable, where tier 2's 92 frames give 1.8×. Delaying the climb keeps rallies in the readable band, which is what gives the dialogue room to land. A playability departure in the same spirit as the 1.4× multiplier below, and the hardware's own thresholds are recorded in *Reference Materials*.

Note that **the slowest tier produces the most wall bounces**, which is counterintuitive and is what makes a steep tier-1 ball the hardest in the game to read. Vertical speed is independent of the horizontal tier, so a steepest return covers 302 px vertically during a tier-1 crossing — about three bounces — against roughly one at tier 3.

**The 1.4× multiplier is a playability decision, playtested rather than derived.** A single global `ball_scale` multiplies both the horizontal tiers and the vertical zone velocities, so the 42-vector model and every return angle carry over exactly — only the clock changes. The derived column stays on record because it is the derivation; 1.4 is a multiplier sitting on top of it.

**Vertical speed** is set solely by which of the paddle's eight zones the ball strikes. The paddle is 6 px tall, subdivided into 8 zones, which map to 7 distinct return velocities. Every value below is multiplied by the same `ball_scale`, which is why the angles are unaffected:

| Zone (top first) | Vertical velocity (derived) |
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

Implemented as a flat lookup — 7 vertical values × 3 horizontal values. **No trigonometry, no per-hit angle math.** The angle table is a consequence, not an input, and is unchanged by `ball_scale`.

**There is no spin.** The original paddle is an analog potentiometer with no velocity signal anywhere in the circuit, so direction of travel at contact cannot and does not affect the return. Return angle is determined entirely by zone and tier.

#### Serve

| Rule | Behavior |
|---|---|
| Delay | 102 frames (~1.7 s) between the point being scored and the ball reappearing |
| Position | Just right of the net — **x = 66**, two pixels clear of it |
| Direction | Horizontal direction is unchanged by a miss, so **the ball is served toward whoever missed it** |
| Vertical velocity | Whatever it was at the moment of the miss |
| Vertical position | The ball continues to travel and bounce vertically, invisibly, throughout the serve delay — so its height on reappearance is effectively arbitrary. This is why the original's serve feels random, and it is reproduced deliberately |
| First serve of a match | Always maximum vertical speed, the steepest angle the model can produce, at horizontal tier 1 |

**The Intro is the other exception.** Its first serve always goes to the player, and every serve after it picks a side at random (`serve_random`). Without this the opening breaks: COM's paddle is dead, so a ball that sails past him counts as *his* miss and the hardware rule serves it straight back at him — the player can take the whole opening without ever touching the ball, and a coin flip decides whether they get to play at all before COM speaks. Random serves also make the opening losable, which is what makes the carried score a real result. Denial clears the flag at the handover.

**There is no exception to the direction rule.** Bargaining's third choice offered `com_serves_every_point` until M14, forcing every serve toward the player; both the option and the axis were cut. The rule now holds everywhere, and reintroducing an override is a design decision to be taken here first.

#### Collision

| Component | Behavior | Key functions |
|---|---|---|
| Walls | Top/bottom playfield bounds and both paddles share one collidable shape. In `attract` two side walls are added so the ball bounces off all four edges; in `level` they are removed and the sides become scoring exits | `walls[]` — `x, y, width, height` |
| Model | A single model throughout all five acts: line-segment intersection between the ball's per-frame movement vector and each wall's near edge, expanded by ball radius. Resolves corners as reliably as flat edges. Chosen because it most closely matches the original hardware's rectangle-region approach, and because it is inherently tunneling-proof at sub-pixel speeds | `ball_intercept()`, `intercept()` |
| Paddle contacts | **Always reverse horizontally**, whichever face was struck. The hardware detects coincidence with a rectangular region and has no faces at all; treating a top/bottom contact as a vertical-only bounce lets the ball carry through the paddle | |
| Multi-ball | The engine operates on a collection of balls, not a single instance, so Anger's three tests are configuration rather than new code. Each ball carries its own position, velocity, tier counter and behavior mode | `balls[]` |

Inner-loop discipline for the swarm: cache globals and table fields into locals, use numeric `for` rather than `foreach`, reject with a cheap AABB test before the exact segment test, break on the first hit, and never call `sqrt()` — compare squared distances.

#### Paddle response

Shipped values: **player `paddle_accel = 0.3`, `paddle_max_speed = 3`**; COM `0.08` / `2.5`. These are playtest values, not derived. Two ratios govern how they feel, and are the thing to reason about when retuning:

- **R** = paddle max speed ÷ the ball's steepest vertical (1.171 × `ball_scale`) = **1.82**. The floor is R ≥ 1.0, below which a steepest-angle ball is vertically unreachable.
- **T** = paddle max speed ÷ accel = **10 frames** to full speed. **Overshoot is governed by T, not R** — there is no momentum on release, so the smallest possible correction is bounded by ramp length. At 0.3 a 4-frame tap moves 3.0 px, half a paddle; at 0.8 the same tap moves 7.8 px. That difference is what makes deliberate zone aiming possible.

The paddle must also be able to cross the 90 px field inside a tier-3 flight (61 frames). It does, in 35 — a 1.75× margin.

**The player's paddle collides two pixels beyond each end** (`paddle_pad = {0,2}`), invisibly. This is a deliberate, symmetric exception to the rule that a wall's logical size is its drawn size, and it is confined to collision: `paddle.y` remains the visible top for drawing, for movement clamping and for zone selection. The eight zones therefore still divide the visible six pixels, and a ball caught by the extension clamps to zone 1 or 8 — it returns as a rim hit, at the steepest angle the model produces. **The 42-vector model is untouched by this**; if the pad is ever folded into `paddle_height` instead, the zone bands widen to 1.25 px and every return angle changes.

**The pad must be applied in two places, and missing either one is silent.** `update_ball()` rejects walls with a cheap swept-AABB test before calling `ball_intercept()`, and *both* read the paddle's vertical extent. Extending only the intercept leaves the AABB gating pad hits on whether the ball's one-frame sweep happens to graze the *visible* box — which makes the extension work only on the side the ball is travelling away from, and not at all on a flat shot. It presents as the paddle getting *worse* near its edges rather than doing nothing, because the behaviour is directional.

**The paddle also catches a ball it sweeps into after the ball has passed it** (`paddle_catch = {0,3}`). Segment intersection detects the ball *crossing* the paddle's face; once past that plane the ball is never tested again, so a paddle moving vertically onto it goes straight through — a miss the player is certain they made, and the phosphor trail smears the ball backwards across the paddle, making it look worse than it is. While the ball is past the face but still within `paddle_catch` pixels of it, a paddle whose padded span covers the ball takes the hit. **3 px is the exact on-screen overlap window** — a radius-1 ball overlaps the 1 px paddle column while its centre is within 3 px of the face — so the save is only ever offered while the two are genuinely touching.

The rescue synthesises the same contact the intercept would have produced, so the ball snaps back to the face, the return angle comes off the real contact height rather than a fixed value, and the rally counter, speed tier, hit sound and Anger's intercept scoring all behave identically.

**This moves toward the 1972 hardware, not away from it.** The original tested rectangle overlap continuously and would have registered this contact; the segment model was adopted for its tunneling proof and silently dropped the overlap case with it.

**A wider pad buys reach by widening the two steepest zones.** The ball's radius already carries contact one pixel past each rim, so the contact span is `6 + 2 + 2×pad` and the whole of each overhang collapses into zone 1 or zone 8. Steepest-return share of the contact span: **41 % at `pad = 0`, 52 % at 1, 60 % at 2.** Since a steep return is the hardest one to chase, pushing the pad up to lengthen rallies works against itself past some point — the two effects trade directly, and this is the ratio to reason about when retuning it.

**Paddle speed is coupled to ball speed.** Both values scale linearly with `ball_scale`, calibrated at `BALL_CAL = 1.4`, holding R and T invariant at any ball speed. This is a tuning device: it keys off `ball_scale`, **not** off the rally tier, and is inert at the default. Deliberately not tier-reactive — a tier change alters only horizontal speed, so the ball's vertical speed and therefore the paddle's tracking requirement are identical at every tier, and coupling to tier would cancel the difficulty ramp. **If `1.4` is ever folded into the speed tables, `BALL_CAL` must become 1 in the same change**, or the paddle silently drops to 2.14 / 0.21.

#### AI

| Component | Behavior |
|---|---|
| Difficulty | One setting for the whole game: **48** frames of reaction delay, **30** px of aiming error scaled by how far the ball still has to travel. It does not vary by act or respond to the score |
| Whiff | **Per-act** `ai_whiff` chance per approach of aiming `AI_WHIFF_OFF` pixels wide, sign chosen at random. Rolled once when the ball turns toward COM and held for that whole approach, so the mistake is a misjudgement rather than a stutter. `0.05` everywhere except Acceptance, which is `0` |
| Targeting | Solves the ball's intercept height algebraically against the paddle face and reflects it off the top/bottom bounds, rather than tracking the ball live. Re-predicts only when the ball changes direction or the tier's reaction delay has elapsed. Aim is jittered by the tier's error scaled by how far the ball still has to travel, so COM converges as the ball approaches |
| Scope | Tracks `balls[1]` only, and idles the paddle whenever that ball is moving away or is in serve delay |

See Game Design → [How COM plays](#how-com-plays--fairness-as-a-story-mechanic).

#### Visual treatment

| Element | Implementation |
|---|---|
| Role indices | Everything draws in **role indices**, which the palette tables map onto each act's real colors: `0` background, `1` paddle/net, `2` ball, `3` score/nickname, `4` trail 1, `5` trail 2, `6` console text, `7` console band background. A display-palette swap remaps *stored pixel values*, so anything needing its own color needs its own index — paddles, net and ball sharing one color would be indistinguishable to the remap |
| Per-act palette | **Two** 16-byte tables per act — the base display palette at `0x5f10` and the scanline palette at `0x5f60` — each written with a single multi-value `poke()`. Because they target the *display* palette they recolor the entire frame including already-drawn pixels, at zero per-object cost. **Both must be written together on act load**, or the scanlines keep the previous act's colors |
| Two palette surfaces | `ACT_PALETTES` (the game surface) and `CLI_PALETTES` (the console surface) are separate tables sharing one index, so the band's background and text are controllable independently of the act. `CLI_PALETTES` rows are `{bg, text, text_dark}`, and the console background does **not** darken under scanlines, matching how the screen background behaves. A **sixth row** exists in both for attract: attract and Denial otherwise share palette 1, and the console could not then be green at attract and white in Denial. Attract is the only place the two surfaces disagree — console background `2` against a screen background of `0`, with green text. Inside an act the console text color equals the act's score color, which is what makes the console inherit COM's palette mechanically rather than by a branch |
| Palette contrast rule | A scanline-palette entry must remain **distinguishable from the darkened background**, not merely be lower in luminance. PICO-8 has only two greens, so Bargaining's bright-green score has no darker sibling that isn't its own background — darkening it made the score vanish on alternate lines. The same trap applies to console green, whose only darker sibling *is* Bargaining's background, so a console line written into Bargaining needs its dark entry changed first. Where no darker color survives the test, shift hue or leave the entry undarkened |
| CRT scanlines | Per-line palette hardware: `poke(0x5f5f, 0x10)`, scanline palette at `0x5f60`–`0x5f6f`, per-line selection bitfield at `0x5f70`–`0x5f7f`. **Scoped to the labels, the score and the console band — never the game area.** Enabled rows are **1–19** and **96–127**. Two mechanisms enforce this together: the bitfield, and the scanline palette being *identity* for background, paddles and ball, so no enabled row can tint them whatever else changes. Density 1/8, with the phase advancing one row every 12 frames. **Rationale:** a faithful scanline is impossible at this resolution — the original's 246 scanlines map onto 96 rows, so a real scanline pair is finer than one pixel we can draw, and anything we render is ~2.5× too coarse. An earlier full-screen version at 50% coverage, animated, caused eye strain and posed a photosensitivity risk. Two caveats: `0x5f60`–`0x5f6f` is shared with `fillp`'s secondary palette, so the two cannot both be used, and **these addresses are undocumented in the PICO-8 manual** (confirmed absent in 0.2.7), so behavior should be re-verified against any future release |
| Horizontal tear | Every 7–17 s a 6-row band is displaced 2 px horizontally and sweeps up the screen in roughly half a second. Applied only to scanline-enabled rows, so the playfield never tears |
| Phosphor glow | On/off per act, and **on in every act**. The whole previous frame is stashed in the otherwise-unused spritesheet (`memcpy(0x0000, 0x6000, 0x2000)`) and redrawn beneath the new frame with `sspr` through a dim mapping. There is **no `cls()`** on this path — the dimmed previous frame *is* the background. Costs ~24% of frame in normal play |
| Phosphor funnel — a trap | The dim mapping funnels roles `1`/`2`/`3`/`6` → trail 1 → trail 2 → background. **Anything outside that set maps to itself, never fades, and leaves a permanent smear on the stashed frame.** Any new role must be added to both the dim mapping and the restore below it. The one exception is a role fully overdrawn every frame — the console band background is a `rectfill`, so it is deliberately left out. The consequence is that dialogue *text* does not glow; in practice the loss is small, since static text's dimmed copy sits exactly under the bright one and was already invisible, and only the scroll-up smear and cursor-blink trail are gone |
| `palt(0, false)` is required | The blit is `sspr`, and color 0 is transparent to sprite drawing by default, so every background pixel of the blit is a no-op and the screen is never actually cleared — PICO-8's own boot console text persists under the playfield indefinitely. Set once at init, alongside `memset(0x0000, 0, 0x2000)` to stop the spritesheet data flashing on frame 0. `cls()` is **not** the fix: it costs 2,052 cycles/frame to clear pixels the blit overwrites anyway |
| `pal()` reset hazard | `pal()` with no arguments resets **all three** palettes — draw, display *and* secondary — wiping both the act's display palette at `0x5f10` and the scanline palette at `0x5f60`. Restore individual draw entries explicitly instead. The symptom is an act rendering in raw role indices: green-on-black |

#### Audio

Reproducing the original's three sounds, all of which were taps off the vertical ball-position counter rather than a dedicated oscillator:

| Sound | Trigger | Frequency | Duration |
|---|---|---|---|
| Hit | Ball contacts a paddle | ~492 Hz | ~16 ms |
| Bounce | Ball contacts the top or bottom bound | ~246 Hz | ~16 ms |
| Score | Ball passes a paddle and exits the field | ~246 Hz | ~240 ms |

All three are muted in `attract`.

**Audio is a human-created asset.** The three sounds above are transcribed from documented reference specifications (frequency and duration), which is transcription rather than authorship, and they are in bounds. Everything else is not. The per-character typewriter cue therefore exists as a **hook that is deliberately silent** — the call site is wired and the sound is left for the author. The same boundary applies to dialogue and to art.

### The Narrative Engine

**Data model:**

| Object | Scope |
|---|---|
| `stage` | One per act, plus the pre-Denial Intro — six in total. The Intro is owned by Denial's `level`, which loads it first and swaps to Denial's own `stage` when the Intro's close trigger fires |
| `section` | One continuous run of lines, entered by a trigger |
| `line` | One rendered line of output, carrying its own hold duration |

Each act's `stage` plugs in its own state machine against a shared framework rather than forking a base class, so per-act behavior — Denial's score-checkpoint branching against Anger's linear gated sequence — is authored independently.

**Authoring surface:**

| Call | Behavior |
|---|---|
| `stage:section(lines, hold)` | Extends the normal flow |
| `stage:branch(lines, hold)` | Appends a section **outside** the flow, reachable only by an explicit jump — an ending cannot be walked into |
| `hold` | Optional second argument to either. A hold section **parks into `idle`** when its last line's duration expires, instead of advancing; only a `goto_section()` from the stage's `machine()` restarts it. This is the whole of Anger's gating — no ball can fire before COM has finished speaking. Denial uses none |
| `stage:pool(lines)` | Appends a section outside the flow and registers it as one entry in the timed non-sequitur pool |
| `stage:goto_section(i)` | Switches content mid-print, pushing the partial line into scrollback. This is how a game event interrupts a line. Also clears `idle` |
| `stage:machine()` | Runs every frame before line advance and can watch any game state |
| `stage:init()` | Called by `stage:reset()` on every act load, so per-act state starts clean |
| `stage.idle` | The stage is silent. Three uses, one flag: **gated** before its opening game event has fired, **resting** between pool firings, and **parked** at the end of a `hold` section. With a pool registered, reaching the end of any section rests instead of finishing |
| `stage.on_complete` | Fires when a stage finishes. The act transition waits on the win/lose branch, so COM gets the last word before the game advances |

A line is a bare string, or `{text, duration}` where it needs a hold other than the default. `stage:pool()` picks at random on each firing and never repeats the entry that fired immediately before. The rest timer is Timed – Med and is reset by any `goto_section()`, which is what makes a score checkpoint both interrupt a printing non-sequitur and restart the gap.

**A level may own a pre-stage.** Denial's owns the Intro, loads it first, and swaps to Denial's own stage when the Intro's close trigger fires. The swap does not re-run `level:load()`, so the score, palette and config carry across — that is what lets the Intro hand the player's points to Denial as the spot. The pre-stage is dropped after it runs, so a rematch loads Denial's stage directly. `pong:configure()` runs **before** `stage:reset()` in `level:load()`, so a stage's `init()` can override config for its own duration.

**`win_section` means the *player* wins.** `stage:resolve(w)` takes the raw winner id (`2` = player, `1` = COM) and the naming is the only thing carrying that meaning — wiring the branches to the opposite triggers is a silent failure that reads as authored lines being wrong.

**Trigger types:**

| Trigger type | Behavior | Example |
|---|---|---|
| Timed | Auto-advances after a duration held **after** the line finishes typing. Short / Med / Long = **45 / 90 / 180 frames** (0.75 / 1.5 / 3 s) | Default line-advance |
| Game event | Advances or switches content in response to gameplay state | Score checkpoint reached; act transition |

All timers are frame-counted at 60 fps, never `time()`-based.

**The console surface (`term`):**

| Member | Behavior |
|---|---|
| `say(text, voice, instant)` | Word-wraps to 31 columns and queues. `instant` prints without the reveal, used for the boot banner. Pushes a blank row when the voice changes and the band already has content |
| `clear()` | Empties the scrollback. Called at stage end only |
| `done()` | True when the current line has finished revealing and nothing is queued |
| `rate` | Frames per character, set from the act's `cli_rate`; default 2 (~30 cps) |

**Geometry.** Rows 96–127 inclusive is **32 rows**. Five text lines at y = 97 / 103 / 109 / 115 / 121, ending at row 125 — four retained scrollback rows plus the line currently revealing. 31 columns from x = 2.

### Resource budget

**The target is the PICO-8 BBS**, which distributes carts as `.p8.png`. That makes the
compressed ceiling the one that decides how much COM gets to say, and it is measured, not
estimated: export a `.p8.rom` and read the PXA header at `0x4300` — two bytes of
decompressed length, then two bytes of compressed length. `0x8000 - 0x4300 = 15,616`.

**Prose costs more per character than code does.** Measured marginally: engine code
**0.26** compressed bytes per raw character, dialogue prose **0.62**. Code back-references
well and English does not. Trimming the engine buys dialogue at well under one for one.


**Every budget is measured at every milestone close, not just the one that has frightened somebody.** That rule exists because of M14: compressed size had been tracked since M12 and was comfortable, while the token count sat unmeasured at 94.4% and the cart went **over the token ceiling mid-milestone and refused to load**. A budget that is not measured is not comfortable, it is unknown.

| Resource | Ceiling | Measured at M14 close, 2026-08-17 | Notes |
|---|---|---|---|
| **Code tokens** | **8,192** | **8,085 — 98.7%, 107 left** | **The binding constraint.** 7,729 (94.4%) at M13, and never measured until it broke. Enforced on **every** format, `.p8` included, so unlike compressed size there is no build that escapes it. A whole string counts as **1 token**, so dialogue is nearly free here — the pressure is entirely code. See #70 |
| Compressed code | 15,616 bytes | 13,552 — 86.8%, 2,064 left | 12,968 (83.0%) at M13, 11,801 (75.6%) at M12. Real, but no longer the budget that runs out first. Enforced on `.p8.png` / `.p8.rom`, which is the BBS format and therefore the release build |
| Characters | 65,535 | 43,474 — 66.3% | **Actively misleading.** It read as roomy on the day compressed size passed 76%, and roomy again on the day tokens ran out. Still the ceiling for a plain `.p8` |
| Sprites | 256 | — | The spritesheet is used as the phosphor frame buffer, not for art |
| SFX / music | 64 / 64 | 3 / 0 | |
| Map | 128 × 32 (+128 × 32 shared) | unused | |
| CPU | **139,810 cycles per frame** at 60 fps | 40% worst case | |

**How each is read.** `INFO()` prints code size, tokens and compressed size together from inside PICO-8, which is the quickest check with a human at the keyboard. Headlessly: compressed size comes from the `.p8.rom` header described above; tokens are reported by `pico8 -x` **only when the cart is over the limit**, so reading the figure while still under it means padding a copy with a known token count and subtracting — 300 statements of `zz=1` is 900 tokens.

**Measured frame cost:**

| Case | % of frame |
|---|---|
| Normal single-ball play, phosphor on | **~24%** |
| 40 balls at tier 3, phosphor off | **12%** |
| 40 balls at tier 3, phosphor on | **40%** |

The 40-ball figure **stopped being a stress configuration at M13**: Anger's Test 3 throws exactly 40 balls with phosphor on, so 40% is the game's shipped worst case rather than a hypothetical. Because the swarm arrives as timed bursts, the measured peak is sixteen balls at once rather than forty, so the real figure sits well below it. Note that the cycles-per-frame convention used here (2²³ cycles/second ÷ 60) is the community reading of the manual's "8 MHz virtual CPU," not a figure the manual states directly.

### Deliberate divergences from the 1972 hardware

Flagged so they don't get "fixed":

| Divergence | Why |
|---|---|
| Paddle control is buttons with acceleration, not an analog knob | Faithful reproduction needs mouse input, unavailable on handhelds. Momentum approximates the felt experience of a physical control better than fixed-speed buttons |
| Ball speed is **1.4×** the derived hardware speed | Playability, playtested. Applied as one global multiplier so every angle carries over exactly |
| The net is centered at x = 64 | The original picture sits slightly left of true center — a documented hardware defect. Meta Pong centers it and places paddles symmetrically at 44 px either side |
| Ball, net and paddle *width* are rounded up | Strict scaling would put all three below one pixel |
| A 32-row console band exists at all | It replaces 32 rows of playfield, which is why the playfield is 128×96 |
| CRT scanlines are scoped, not full-screen | A faithful scanline is finer than one pixel at this resolution; full-screen coverage caused eye strain and posed a photosensitivity risk |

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

- **Class diagram:** [Tech Design → Architecture](#architecture) — kept on this page as Mermaid, so it changes in the same edit as the design it describes.
- **PICO-8 documentation:** [manual](https://www.lexaloffle.com/dl/docs/pico-8_manual.html) · [changelog](https://www.lexaloffle.com/dl/docs/pico-8_changelog.txt) · [PICO-8 Wiki memory map](https://pico8wiki.com/index.php?title=Memory)
- **Helpful development and math guides:** [Javascript Pong Tutorial](https://codeincomplete.com/articles/javascript-pong/) · [Machine Specs](https://www.arcade-history.com/?n=pong&page=detail&id=2007)
