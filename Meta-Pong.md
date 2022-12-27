# Meta Pong Dev Wiki

Meta Pong is a Pong copy that adds an AI component and new types of gameplay.

## Story
A original copy of the 1972 Pong arcade game has come to life and decided to take on humanity by unlocking a 1 player mode. Pong believing it has ultimate intelligence thinks it can't be beaten, and is incredulous when it is defeated the first time. This causes the machine to create escalating challenges the player must pass in order to advance or it is game over. After all challenges are complete the Pong AI realizes the logic created in 1972 is still too dumb to compete with humanity and transforms itself into a coffee machine.

## Reference Materials
Pong Wikipedia: [Pong](https://en.wikipedia.org/wiki/Pong)
> ![1972 Pong Arcade Machine](https://upload.wikimedia.org/wikipedia/commons/thumb/3/32/Signed_Pong_Cabinet.jpg/440px-Signed_Pong_Cabinet.jpg)

Pong was created by Allan Alcorn for Atari's first video game, the previous two were created under Syzergy company name. The game was originally going to be a training task for future developers to create new video games. It turned out to be a fun and lucrative project so was moved into mass production. Meta Pong will use this backstory as the initial seeds of the AI that awakens to challenge the player after it feels bad the player doesn't have a friend to play the 2 player game.

[Original 1972 Gameplay video](https://www.youtube.com/watch?v=fiShX2pTz9A)

[Details how the algorithm works](https://www.gamesver.com/how-to-win-at-pong-arcade-video-game-tips-tricks-strategies/)
* Speed increase on the 4th and 12th volley, not every hit
* Paddles are 7 blocks high
* Each block has a predetermined angle set to the speed
* The middle block always hit the ball back at a horizontal line
* The other six have a set angle based on volley speed (1-3, 4-11, 12+)
* The serve carries on from the angle it left the screen

[Pong Mechanics Wiki](https://gamemechanics.fandom.com/wiki/Pong)
* Three moving parts (2 paddles and a ball)
* Both paddles are controlled by humans
* The ball will sometimes be served randomly to one player or the other (on game start? Seems to serve to the losing player after a point is scored)

PDF file for Lawn_Tennis (need a link, downloaded on my phone)

ATARI PONG E CIRCUIT ANALYSIS & LAWN TENNIS (pong-story.com)
* Ball is 4 lines of video signal
* Sounds are played when the ball is struck with a bat, bounces off walls, or when a point is scored
* The original game predates microprocessors and is a hard wired set of logic gates and transistors
* The ball can have 42 distinct velocity vectors or directions and speeds

## Development
* Platform: Pico-8
* Language: Lua
* Repository: [Pong.p8](https://github.com/akinlin/Pico/blob/master/pong.p8)

The game begins as an exact replica of the 1972 arcade game, including responsiveness, graphics and animation. The game is overall fairly fluid and relies on simple box and ball collision detection and spin mechanics. In the later challenges the game adds more paddles, enlarges the ball, but for the most part will use the same physics algorithms. This is also a bit of a limitation of Pico-8 and Lua as it isn't suitable for more advance processing.
> ![Gameplay](https://upload.wikimedia.org/wikipedia/commons/6/62/Pong_Game_Test2.gif)

### Key design aspects to ensure it is a quality replica

Notes from Allen Alcorn's changes
> He divided the paddle into eight segments to change the ball's angle of return. For example, the center segments return the ball at a 90° angle in relation to the paddle, while the outer segments return the ball at smaller angles. He also made the ball accelerate the longer it remained in play; missing the ball reset the speed. Another feature was that the in-game paddles were unable to reach the top of the screen. This was caused by a simple circuit that had an inherent defect. Instead of dedicating time to fixing the defect, Alcorn decided it gave the game more difficulty and helped limit the time the game could be played; he imagined two skilled players being able to play forever otherwise

Phosphor afterglow and horizontal scan line example

![Screen Artifact Examples](http://www.e-basteln.de/img/pong/upscaler_detail.jpg)

### Challenges adapting Pong to PICO-8
* Mimicking paddle controls with keyboard controls
* Replicating the graphical artifacts with a CRT
* Adding Pong AI interactions

### Helpful development and math guides
[Javascript Pong Tutorial](https://codeincomplete.com/articles/javascript-pong/)

[Machine Specs](https://www.arcade-history.com/?n=pong&page=detail&id=2007)

### Gameplay
The start of the original arcade game is just an endless bouncing ball until a coin is inserted which starts the 2 player game. 

The screen is really just a state in-between game matches. As the game is basically only two modes (in-between match and match). 

The scores as visible as is the dotted line separating the sides of the table. The scores retain the previous match scores and as such will always show one of the player with a score of 11 (once a player hits 11 the game ends and stiches back to the in-between mode.

On initial start (plug in the machine) of the game the  score appears to be random junk in the memory, but its hard to tell for sure. Will need to compare with other videos. Also the score of one of the numbers is offset, but again may not be representative of all machines and will need cross reference to confirm.

**Flow Chart of the Original Arcade Machine:**

![original_flow](https://user-images.githubusercontent.com/4650788/209723306-8119b8ca-ec1d-4dd5-bdd4-2bd5e5420fff.png)
[Created with apps.diagrams.net](https://app.diagrams.net/)

The Flow chart becomes much more complex once the AI is introduced as it will become a fully scripted sequence once it "awakens".