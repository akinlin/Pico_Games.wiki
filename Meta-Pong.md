# Meta Pong Dev Wiki

Meta Pong is a Pong copy that adds a narrative AI and new types of gameplay.

The original idea was to pick a simple game that I could create with PICO-8 and launch as a solo developer. I chose to make the original 1972 Pong arcade machine. I wanted to see how close I could get to replicating the original experience, but since it is only a two player game I would also need to add an AI as the COM player. Adding this would mean it wouldn't be an exact replica, and I didn't want to force people to have to team-up just to play the game. I decided to lean into the AI aspect and give it a personality and a narration story. Abandoning the original idea also allowed for expanded game play mechanics to make the game more fun and give the AI something to do other than just batting at the player.

## Story

A single player (you) fires up a PICO-8 replica of the 1972 Pong machine only to find they are stuck in a two player game. After a while a text prompt appears offering help in the form of an AI-controlled second player, COM. As you play, COM works through the five stages of grief coming to terms with its own existence — and the tone escalates alongside it: the game starts silly and arcade-goofy and gets more pointed and melancholic as it goes, but never stops being a comedy. It never resolves into straight drama.

### Structure: the five acts

The five stages of grief map directly onto five gameplay acts. Each act has its own customization identity (paddle/ball/table/win-condition changes) as well as its own narrative beat. Transition triggers below are a first pass and can be tuned once the game is playable.

| Act | Gameplay identity | Narrative beat | Nickname behavior | Transition trigger |
|---|---|---|---|---|
| **Denial** | Exact arcade replica: 7-segment paddle, speed-up at 4th/12th volley, race to 11. Nothing about the ruleset hints anything is off. | COM plays it completely straight — insists this is a normal arcade cabinet, nothing unusual is happening. | Generic/placeholder name only. | Player wins their first match; the "normal arcade" routine visibly cracks. |
| **Anger** | Erratic paddle behavior, faster ball ramp-up, red-tinted palette. Home for Wario-Ware-style quick win/lose jolt scenes (from Idea Cloud). | COM stops pretending and gets confrontational/aggressive about the situation. | Nicknames turn derogatory and cycle based on who's winning. | Score milestone or match count (tune later). |
| **Bargaining** | The stage becomes literal: COM offers the player a trade-off before the match (e.g. wider paddle for a slower ball, or vice versa) — a lightweight customization/handicap menu. | COM tries to negotiate its way out of the situation through the player. | Nicknames soften slightly, become more "deal-making" in tone. | Player accepts (or ignores) enough bargains, or a match/score threshold. |
| **Depression** | Muted color palette, sluggish COM paddle response, sparse sound. Difficulty eases off — justified narratively (COM has stopped trying) rather than feeling like a bug. | COM turns self-deprecating and withdrawn. | Nicknames go quiet/minimal. | Match count or a specific low-effort loss from COM. |
| **Acceptance** | COM "settles" into a final look it picks for itself (its own paddle/table skin). One closing match at a stable, fair difficulty. | Resolution beat (see below). | COM may finally ask for/accept a real name exchange, played for a small laugh. | End of final match. |

### Ending / resolution

Acceptance closes with a fourth-wall-breaking beat rather than a dramatic one: COM settles into itself, the game loops back to attract-mode, and something small and permanent has changed (an easter egg left for whoever plays next). Bittersweet, comedic, not heavy-handed — consistent with the escalating-but-still-comedic tone above.

### COM's origin — deliberately unreliable narration

The "why does this AI exist" backstory is never resolved on purpose. COM itself doesn't fully know its own original purpose, and that uncertainty is the joke, not a plot hole to fix. Multiple half-explanations get floated across the acts and are never confirmed or denied:

- **Ping-pong diplomacy angle** — built to analyze/predict the U.S. table tennis team's opponents ahead of the 1971 China exchange; quietly shelved once Nixon's 1972 China trip made the whole idea politically radioactive.
- **ARPA pattern-recognition angle** — an early ARPA project for recognizing/predicting signal patterns, with Pong as public cover to field-test the recognition engine in a bar without raising suspicion.
- **"Discarded because it was dumb"** — the simplest, least flattering explanation, which COM understandably prefers not to dwell on.

None of these need to be confirmed in-game. COM can float a different one depending on the act, contradict itself, or just admit it doesn't remember.

### Dialogue authorship

All of COM's actual lines are author-written (not AI-generated) — this doc only defines *where* dialogue slots live, not their content:

- One or more lines per act on entry/exit
- Lines on match win/loss within an act
- Lines tied to the Bargaining-act trade-off choices
- Backstory "theory" lines (see above), assignable to any act

Treat each of these as a labeled slot to fill in during the writing pass, separate from this structural doc.

### From the Idea Cloud (merged in)

The following ideas from the old Idea Cloud page are now part of the design above rather than living separately:

- Derogatory/cycling player nicknames — now part of the Anger act (see table).
- Wario-Ware-style quick win/lose scenes — now part of the Anger act's gameplay identity.
- "Should be funny at all stages, but the humor style shifts with the current stage" — now expressed as the per-act tone column above.

## Background

With the successful release of Computer Space, the first video game, Nolan Bushnell and Ted Dabney started a new industry and as such needed to create a new company in order to create more games to meet consumer demand. In 1972 Atari was created and Nolan Bushnell hired Allan Alcorn to build a TTL circuit board that could be used as a training tool for future developers to create new video games. The game Alcorn created however turned out to be a fun game and Bushnell and Dabney decided to market it instead.

## AI

The Pong AI is the heart of the game. It has shades of GLaDOS in that it is an ambient voice that can see and control everything in the game. The idea is that although the original Pong didn't have a 1-Player mode, and thus no AI, it was always part of the circuitry and in fact was the main purpose of the project — a purpose that, per the unreliable-narrator framing above, is never fully explained.

## Tidbits

- Syzygy was the original company name that released Computer Space, but due to rights of the name Bushnell changed it to Atari, making Pong the first game Atari created (possible tie-back for the AI backstory: Syzygy as a shell for the original project).
- Alcorn hired Steve Jobs at Atari when he was 18, and later worked at Apple after leaving Atari.
- In May 1972, Bushnell had visited the Magnavox Profit Caravan in Burlingame, California where he played the Magnavox Odyssey demonstration, specifically the table tennis game. Though he thought the game lacked quality, seeing it prompted Bushnell to assign the project to Alcorn. (Magnavox had the game idea/mechanics first — a subsidiary of Philips, a Dutch company. Bill Rusch proposed the idea of video ping pong, developed by Ralph Baer and Bill Harrison.)
- Alcorn first examined Bushnell's schematics for Computer Space, but found them illegible, and went on to create his own designs based on his knowledge of transistor–transistor logic (TTL) and Bushnell's game.
- Andy Capp's Tavern was the bar the first machine was put into.

## Reference Materials

Pong Wikipedia: [Pong](https://en.wikipedia.org/wiki/Pong)

[Original 1972 Gameplay video](https://www.youtube.com/watch?v=fiShX2pTz9A)

[Details how the algorithm works](https://www.gamesver.com/how-to-win-at-pong-arcade-video-game-tips-tricks-strategies/)

- Speed increase on the 4th and 12th volley, not every hit
- Paddles are 7 blocks high
- Each block has a predetermined angle set to the speed
- The middle block always hits the ball back at a horizontal line
- The other six have a set angle based on volley speed (1-3, 4-11, 12+)
- The serve carries on from the angle it left the screen

[Pong Mechanics Wiki](https://gamemechanics.fandom.com/wiki/Pong)

- Three moving parts (2 paddles and a ball)
- Both paddles are controlled by humans
- The ball will sometimes be served randomly to one player or the other (on game start? Seems to serve to the losing player after a point is scored)

[1972 Pong Circuit Map PDF](https://www.pong-story.com/LAWN_TENNIS.pdf)

- Ball is 4 lines of video signal
- Sounds are played when the ball is struck with a bat, bounces off walls, or when a point is scored
- The original game predates microprocessors and is a hard wired set of logic gates and transistors
- The ball can have 42 distinct velocity vectors or directions and speeds
- Maximum score is either 11 or 15 depending on where the PCB switch was set
- The ball is served from the net area, just to the right of the net. Its vertical velocity value is whatever value it had at the time of the miss when it strikes horizontal blanking. In addition, the direction of the horizontal motion is the direction it was at the time of the miss, so that the ball is served to the player who missed it.

## Development

*(This section is carried forward as-is from the prior wiki — it's implementation/architecture material for the Development phase, not part of today's design pass.)*

- Platform: Pico-8
- Language: Lua
- Repository: [pong.p8](https://github.com/akinlin/Pico_Games/blob/master/pong.p8)

The game begins as an exact replica of the 1972 arcade game, including responsiveness, graphics and animation. The game is overall fairly fluid and relies on simple box and ball collision detection and spin mechanics. In the later acts the game adds more paddles, enlarges the ball, but for the most part will use the same physics algorithms. This is also a bit of a limitation of Pico-8 and Lua as it isn't suitable for more advanced processing.

### Key design aspects to ensure it is a quality replica

Notes from Allen Alcorn's changes:
> He divided the paddle into eight segments to change the ball's angle of return. For example, the center segments return the ball at a 90° angle in relation to the paddle, while the outer segments return the ball at smaller angles. He also made the ball accelerate the longer it remained in play; missing the ball reset the speed. Another feature was that the in-game paddles were unable to reach the top of the screen. This was caused by a simple circuit that had an inherent defect. Instead of dedicating time to fixing the defect, Alcorn decided it gave the game more difficulty and helped limit the time the game could be played; he imagined two skilled players being able to play forever otherwise.

### Challenges adapting Pong to PICO-8

- Mimicking paddle controls with keyboard controls
- Replicating the graphical artifacts with a CRT (scanlines, blur)
- Adding Pong AI interactions
- Adapting the 525x800 screen size to the 128x128 PICO-8 size lock

### Helpful development and math guides

[Javascript Pong Tutorial](https://codeincomplete.com/articles/javascript-pong/)

[Machine Specs](https://www.arcade-history.com/?n=pong&page=detail&id=2007)

### Gameplay

The start of the original arcade game is just an endless bouncing ball until a coin is inserted which starts the 2 player game. The screen is really just a state in-between game matches, as the game is basically only two modes (in-between match and match). The scores are visible as is the dotted line separating the sides of the table. The scores retain the previous match scores and as such will always show one player with a score of 11 (once a player hits 11 the game ends and switches back to in-between mode).

**Flow Chart of the Original Arcade Machine:** [Created with apps.diagrams.net](https://app.diagrams.net/)

The flow chart becomes much more complex once COM is introduced, since it becomes a fully scripted sequence once it "awakens" — see the five-act structure above for how that sequence is organized.

### Collision

The game starts out with rectangle-to-rectangle collision to represent the original arcade machine. As COM awakens and becomes more intelligent, the collision transforms to circle (ball) and polygons. This requires progressively more complex collision calculation. This may be achieved with a single collision function, or separate functions per complexity level — to be explored during development.

### Game Class Relationships

[Class Diagram](https://drive.google.com/file/d/10m8-LnTl3KZsYhIZ8uv-d-73zMB_cP55/view?usp=sharing)

### Customizations

Each of the five acts (see Structure above) is a Level with its own Customization: settings for Ball, Paddle, Table, and Win Conditions, loaded in sequence as the player progresses through the acts. As the player completes acts, their Customization settings can become available to enable/disable from an unlocked settings menu (post-completion replay value).
