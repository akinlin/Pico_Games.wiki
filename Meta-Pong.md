# Meta Pong Dev Wiki

Meta Pong is a Pong copy that adds a narrative AI and new types of gameplay.

The original idea was to pick a simple game that I could create with PICO-8 and launch as a solo developer. I chose to make the original 1972 Pong arcade machine. I wanted to see how close I could get to replicating the original experience, but since it is only a two player game I would also need to add an AI as the COM player. Adding this would mean it wouldn't be an exact replica, and I didn't want to force people to have to team-up just to play the game. I decided to lean into the AI aspect and give it a personality and a narration story. Abandoning the original idea also allowed for expanded game play mechanics to make the game more fun and give the AI something to do other than just batting at the player.

This wiki is organized into three parts: **Game Design** (the settled design/story/player-experience outline), **Tech Design** (how it gets built — rendering, sound, physics, and translating real Pong hardware into Lua/PICO-8), and **Reference Materials** (historical and hardware source material that feeds the other two sections).

> **A note on AI use:** The concept, game design, art, sound, and dialogue for Meta Pong are all created by the author. This wiki's documentation and the game's code are developed with AI assistance.

---

## Game Design

### Premise

A single player (you) fires up a PICO-8 replica of the 1972 Pong machine only to find they are stuck in a two player game. After a while a text prompt appears offering help in the form of an AI-controlled second player, COM. As you play, COM works through the five stages of grief coming to terms with its own existence — and the tone escalates alongside it: the game starts silly and arcade-goofy and gets more pointed and melancholic as it goes, but never stops being a comedy. It never resolves into straight drama.

The baseline ruleset for the earliest part of the game is an exact replica of the real 1972 machine — see [Reference Materials](#reference-materials) for the sourced hardware behavior (serve rules, scoring, paddle segments, speed-up timing) that the replica is built from.

### Structure: the five acts

The five stages of grief map directly onto five gameplay acts. Each act has its own customization identity (paddle/ball/table/win-condition changes) as well as its own narrative beat. Transition triggers below are a first pass and can be tuned once the game is playable.

| Act | Gameplay identity | Narrative beat | Nickname behavior | Transition trigger |
|---|---|---|---|---|
| **Denial** | Exact arcade replica: 7-segment paddle, speed-up at 4th/12th volley, race to 11. Nothing about the ruleset hints anything is off. | COM plays it completely straight — insists this is a normal arcade cabinet, nothing unusual is happening. | Generic/placeholder name only. | Player wins their first match; the "normal arcade" routine visibly cracks. |
| **Anger** | Erratic paddle behavior, faster ball ramp-up, red-tinted palette. Home for Wario-Ware-style quick win/lose jolt scenes. | COM stops pretending and gets confrontational/aggressive about the situation. | Nicknames turn derogatory and cycle based on who's winning. | Score milestone or match count (tune later). |
| **Bargaining** | The stage becomes literal: COM offers the player a trade-off before the match (e.g. wider paddle for a slower ball, or vice versa) — a lightweight customization/handicap menu. | COM tries to negotiate its way out of the situation through the player. | Nicknames soften slightly, become more "deal-making" in tone. | Player accepts (or ignores) enough bargains, or a match/score threshold. |
| **Depression** | Muted color palette, sluggish COM paddle response, sparse sound. Difficulty eases off — justified narratively (COM has stopped trying) rather than feeling like a bug. | COM turns self-deprecating and withdrawn. | Nicknames go quiet/minimal. | Match count or a specific low-effort loss from COM. |
| **Acceptance** | COM "settles" into a final look it picks for itself (its own paddle/table skin). One closing match at a stable, fair difficulty. | Resolution beat (see below). | COM may finally ask for/accept a real name exchange, played for a small laugh. | End of final match. |

### Ending / resolution

Acceptance closes with a fourth-wall-breaking beat rather than a dramatic one: COM settles into itself, the game loops back to attract-mode, and something small and permanent has changed (an easter egg left for whoever plays next). Bittersweet, comedic, not heavy-handed — consistent with the escalating-but-still-comedic tone above.

### COM's origin — deliberately unreliable narration

The "why does this AI exist" backstory is never resolved on purpose. COM itself doesn't fully know its own original purpose, and that uncertainty is the joke, not a plot hole to fix. Multiple half-explanations get floated across the acts and are never confirmed or denied (see [Reference Materials](#reference-materials) for the real history each theory is drawn from):

- **Ping-pong diplomacy angle** — built to analyze/predict the U.S. table tennis team's opponents ahead of the 1971 China exchange; quietly shelved once Nixon's 1972 China trip made the whole idea politically radioactive.
- **ARPA pattern-recognition angle** — an early ARPA project for recognizing/predicting signal patterns, with Pong as public cover to field-test the recognition engine in a bar without raising suspicion.
- **"Discarded because it was dumb"** — the simplest, least flattering explanation, which COM understandably prefers not to dwell on.

Whatever the true origin, the game's framing is that COM has effectively been dormant/incubating inside the machine for decades (fed by whatever network or data access its original theory implies) and has only now gained enough capability to "awaken" and interact with the player — a nod to how far AI has actually come since 1972, without needing to explain the mechanism.

### Dialogue authorship

All of COM's actual lines are author-written (not AI-generated) — this doc only defines *where* dialogue slots live, not their content:

- One or more lines per act on entry/exit
- Lines on match win/loss within an act
- Lines tied to the Bargaining-act trade-off choices
- Backstory "theory" lines (see above), assignable to any act

Seed lines already drafted (act placement still TBD):
> "I wasn't much of a teacher. All I really did was say 'good play' when they scored."

> "My name is COM by the way... or at least that's what they call me."

Treat every other bullet above as a labeled slot to fill in during the writing pass.

### Open creative threads (parking lot)

Ideas that came up but haven't been decided into the design one way or the other — kept here instead of quietly dropped:

- COM believes it has a special, still-relevant purpose (e.g. it's convinced it will train US athletes to Olympic success) — could be its own running joke, independent of which origin theory is "true."
- A late-game gag where COM's "predict the best volley return" logic is revealed to be structurally the same thing as a natural-language assistant predicting the next word — i.e. the punchline is that ping-pong prediction and modern chat AI were always the same trick.
- Related framing: COM's original training task (predict opponent's next move) as a direct analogy to next-word text prediction.

---

## Tech Design

*Scope: rendering/visuals, sound, physics, and translating the real Pong hardware behavior into Lua/PICO-8.*

### Platform & repository

- Platform: PICO-8
- Language: Lua
- Repository: [pong.p8](https://github.com/akinlin/Pico_Games/blob/master/pong.p8)

### Rendering & visuals

The game begins as an exact replica of the 1972 arcade game, including responsiveness, graphics and animation, then evolves its visual identity per-act (see Game Design structure table).

Known challenges:
- Mimicking paddle controls with keyboard controls
- Replicating CRT-era graphical artifacts (scanlines, phosphor blur/afterglow) — see the reference photo in [Reference Materials](#reference-materials)
- Adapting the original 525×800 signal-based screen to the 128×128 PICO-8 size lock
- Adding COM's visual/UI presence on top of the replica without breaking the Denial-act illusion
- Graphics should support real-time changes to customizations based on gameplay events and timers (not just at level load)

Current build progress:

![Gameplay](https://camo.githubusercontent.com/d04e654268227c6aea638365e6ff944abe04bdb43f2728555b894672e47ccef5/68747470733a2f2f75706c6f61642e77696b696d656469612e6f72672f77696b6970656469612f636f6d6d6f6e732f362f36322f506f6e675f47616d655f54657374322e676966)
![Screenshot_20221228_011550](https://user-images.githubusercontent.com/4650788/209788733-1b88bb5f-b2fc-409a-86d7-1afae3868ff3.png)

### Physics & collision

The game starts out with rectangle-to-rectangle collision to represent the original arcade machine. As COM awakens and becomes more intelligent (per the five-act structure), the collision transforms to circle (ball) and polygons, requiring progressively more complex collision calculation — either a single collision function or separate functions per complexity level (to be decided during development).

Paddle/angle logic to implement, per Allan Alcorn's original design (see [Reference Materials](#reference-materials) for the full sourced algorithm):
> He divided the paddle into eight segments to change the ball's angle of return — center segments return the ball at 90°, outer segments at smaller angles. The ball accelerates the longer it stays in play; missing it resets the speed. Paddles can't reach the top of the screen, due to an inherited circuit defect Alcorn kept instead of fixing, since it added difficulty and capped how long two skilled players could rally forever.

Known bug: corner collision is not detected well ([issue #5](https://github.com/akinlin/Pico_Games/issues/5)).

![Basic Collision - Rect overlapping Rect drawio](https://user-images.githubusercontent.com/4650788/221343752-74339a60-5962-41b4-8af2-0376ba146ebe.png)

### Customization system

Each of the five acts (see Game Design structure) is a Level with its own Customization: settings for Ball, Paddle, Table, and Win Conditions, loaded in sequence as the player progresses through the acts. As the player completes acts, their Customization settings can become available to enable/disable from an unlocked settings menu (post-completion replay value).

Open questions, tracked as issues:
- Best way to store/load dialogue and customization configs ([#25](https://github.com/akinlin/Pico_Games/issues/25))
- Use `game_manager` and `level` to manage the Pong game itself ([#26](https://github.com/akinlin/Pico_Games/issues/26))

### Narrative / dialogue system

Conceptually, this is two very simple games running at once: a quick-action Pong game and a text-driven narrative game.

Open architecture questions:
- Are events and timers the same construct here, or two different systems?
- Finalize the main object list: game manager, level, dialogue, pong ([#26](https://github.com/akinlin/Pico_Games/issues/26))
- Need an object diagram with functionality details
- Need a sequence diagram covering game manager, level, dialogue, and pong objects

Related open issues:
- Add dialog system ([#21](https://github.com/akinlin/Pico_Games/issues/21))
- Review the eventing system in `dialogue_system` ([#22](https://github.com/akinlin/Pico_Games/issues/22))
- Investigate using P8SCII for the textbox ([#24](https://github.com/akinlin/Pico_Games/issues/24))
- Work out the dialogue tree ([#27](https://github.com/akinlin/Pico_Games/issues/27))
- POC: test text fitting within a defined space ([#28](https://github.com/akinlin/Pico_Games/issues/28))

### Sound

- Start with basic Pong sounds (paddle hit, ball bounce, wall bounce, score)
- Sounds for dialogue emphasis and pseudo-speaking audio
- Tracked as [issue #18](https://github.com/akinlin/Pico_Games/issues/18)

### Game class relationships

[Class Diagram](https://drive.google.com/file/d/10m8-LnTl3KZsYhIZ8uv-d-73zMB_cP55/view?usp=sharing)

![Class Diagram](https://camo.githubusercontent.com/621b9466bde3e864d198edfa3bead3028b2b3a3b3060b1172262ec2806a92b00/687474703a2f2f64726976652e676f6f676c652e636f6d2f66696c652f642f31306d382d4c6e546c334b5a735968495a3875762d642d37337a4d425f635035352f766965773f7573703d73686172696e67)

### Naming convention

Not yet settled — tracked as [issue #23](https://github.com/akinlin/Pico_Games/issues/23).

### Helpful development and math guides

[Javascript Pong Tutorial](https://codeincomplete.com/articles/javascript-pong/)

[Machine Specs](https://www.arcade-history.com/?n=pong&page=detail&id=2007)

### Open issues tracker

Full list, including epics like [Build a 1972 arcade Pong replica (#17)](https://github.com/akinlin/Pico_Games/issues/17) and [Finish RigidBody physics (#20)](https://github.com/akinlin/Pico_Games/issues/20): [github.com/akinlin/Pico_Games/issues](https://github.com/akinlin/Pico_Games/issues)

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

[Created with apps.diagrams.net](https://app.diagrams.net/)

### Algorithm details

[How the algorithm works](https://www.gamesver.com/how-to-win-at-pong-arcade-video-game-tips-tricks-strategies/)

- Speed increase on the 4th and 12th volley, not every hit
- Paddles are 7 blocks high
- Each block has a predetermined angle set to the speed
- The middle block always hits the ball back at a horizontal line
- The other six have a set angle based on volley speed (1-3, 4-11, 12+)
- The serve carries on from the angle it left the screen

### Pong mechanics

[Pong Mechanics Wiki](https://gamemechanics.fandom.com/wiki/Pong)

- Three moving parts (2 paddles and a ball)
- Both paddles are controlled by humans
- The ball will sometimes be served randomly to one player or the other (on game start? Seems to serve to the losing player after a point is scored)

### Circuit map / hardware schematic

[1972 Pong Circuit Map PDF](https://www.pong-story.com/LAWN_TENNIS.pdf)

- Ball is 4 lines of video signal
- Sounds are played when the ball is struck with a bat, bounces off walls, or when a point is scored
- The original game predates microprocessors and is a hard wired set of logic gates and transistors
- The ball can have 42 distinct velocity vectors or directions and speeds
- Maximum score is either 11 or 15 depending on where the PCB switch was set
- The ball is served from the net area, just to the right of the net. Its vertical velocity value is whatever value it had at the time of the miss when it strikes horizontal blanking. In addition, the direction of the horizontal motion is the direction it was at the time of the miss, so that the ball is served to the player who missed it.

### Screen artifacts (CRT reference)

![Screen Artifact Examples](https://camo.githubusercontent.com/8b6df7ca892bc769fddf590922b8fb9d16f62bca50b5c85fb1b6a52a84f9517a/687474703a2f2f7777772e652d62617374656c6e2e64652f696d672f706f6e672f75707363616c65725f64657461696c2e6a7067)

### Media

Pong Wikipedia: [Pong](https://en.wikipedia.org/wiki/Pong)

> ![1972 Pong Arcade Machine](https://camo.githubusercontent.com/85136327e40499dfefb4c191ad641c5de1133241d1026ee5a3ba25b34e39e844/68747470733a2f2f75706c6f61642e77696b696d656469612e6f72672f77696b6970656469612f636f6d6d6f6e732f332f33322f5369676e65645f506f6e675f436162696e65742e6a70672f34343070782d5369676e65645f506f6e675f436162696e65742e6a7067)

[Original 1972 Gameplay video](https://www.youtube.com/watch?v=fiShX2pTz9A)
