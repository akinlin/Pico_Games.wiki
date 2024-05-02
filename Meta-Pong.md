# Meta Pong Dev Wiki

Meta Pong is a Pong copy that adds an AI component and new types of gameplay.

The idea came from wanting to make an exact replica of the original 1972 Pong arcade machine for the PICO-8 system, but since it is only a two player game. Adding an AI for better console experience and debugging, would mean it wouldn't be an exact replica. Maybe the AI was there all along, but hidden, and much more advanced than a simple line segment prediction algorithm. 

## Story
A original copy of the 1972 Pong arcade game has come to life and decided to take on humanity by unlocking a 1 player mode. Pong, believing it has ultimate intelligence, thinks it can't be beaten and is incredulous when it is defeated the first time. This causes the machine to create escalating challenges the player must pass in order to advance in order to prove its superior intelligence. After all challenges are complete the Pong AI realizes the logic created in 1972 is still not advanced enough to compete with humanity, which is why it was abandoned in the first place, and transforms itself into a [coffee machine], which turns out to be a perfect use for its level of AI.

The Pong project was actually a military plot to create AI to attack the (Russians? Need to research world history in 1972 to get ideas of the purpose of the AI. Something dumb that was abandoned and never planned to be released. Maybe the AI thinks is has a special purpose but doesn't know the original plans were cancelled). The AI that was built was (discarded because it was dumb?) and to cover their tracks slapped a copy of a table tennis game to hid it in a bar (Andy' Cap maybe being selected as the first place to showcase it may be relevant here. Spying on someone?). Once the game proved to be profitable new versions without the AI were mass produced for sale and the board was forgotten in the lust to cash in on the video game boom. The original board and hidden AI were examined and reproduced over the years until eventually a PICO-8 version was created using the schematics of the original board which included the AI. 


**ideas to flesh out**
* AI wakes up for the first time? Or has been collecting knowledge all these years growing smarter?
* Need to figure out the government purpose (Table tennis training for Olympics)
* AI thinks it is special for some reason (will train US ping-pong athletes to Olympic success)
* AI restarts at the beginning of each game, reawakening again to explain the way the game works
* Is the AI fully scripted (probably easier to build) or have variable responses (adds to the interactive/reply experience)
* AI starts out cocky but as it continues to lose to the player it becomes despondent and realizes it is a simple early 1970s technology
* Nixon visited China in Feb 1972, maybe he saw how good the country was at ping-pong and decided to train the US to compete.
* AI is designed to determine the best volley return which just happens to be similar to natural language speaking AI.
* The final realization of the pong AI is that natural language speaking AI is equivalent to a household assistant.
* AI was trained to respond predicted next move in English text.
* Timeline 1972: Feb Nixon goes to China, May Busnell meets with Magnavox Dutch working on ping-pong training, August Pong installed in Andy Cap's.



### Background
With the successful release of Computer Space, the first video game, Nolan Bushnell and Ted Dabney started a new industry and as such needed to create a new company in order to create more games to meet consumer demand. In 1972 Atari was created and Nolan Bushnell hired Allan Alcorn to build a TTL circuit board that could be used as a training tool for future developers to create new video games. The game Alcorn created however turned out to a fun game and Bushnell and Dabney decided to market it instead. 

### AI
The Pong AI is the heart of the game. It has shades of GlaDos in that it is an ambient voice that can see and control everything in the game. The idea is that although the original Pong didn't have a 1-Player mode, and thus no AI, it was always part of the circuitry and in fact was the main purpose of the project. 

### Tidbits
* Syzygy was the original company name that released Computer Space, but due to rights of the name Bushnell changed it to Atari, making Pong the first game Atari created (maybe some tie back to Syzygy with the AI, Syzygy was a military project? had to change name to cover up true identity?)
* Alcorn hired Steve Jobs at Atari when he was 18, and later worked at Apple after leaving Atari (just name drop? maybe more? deeper tech/military connection)
* In May 1972, Bushnell had visited the Magnavox Profit Caravan in Burlingame, California where he played the Magnavox Odyssey demonstration, specifically the table tennis game. Though he thought the game lacked quality, seeing it prompted Bushnell to assign the project to Alcorn. (Magnavox had the game idea/mechanics first. Subsidiary of Philips a Dutch company, military connection? Bill Rusch proposed the idea of video ping pong, developed by Ralph Baer and Bill Harrison)
* Alcorn first examined Bushnell's schematics for Computer Space, but found them to be illegible. He went on to create his own designs based on his knowledge of transistor–transistor logic (TTL) and Bushnell's game (Bushnell was a crappy coder)
* Andy's Cap was the bar the first machine was put into

## Reference Materials
Pong Wikipedia: [Pong](https://en.wikipedia.org/wiki/Pong)
> ![1972 Pong Arcade Machine](https://upload.wikimedia.org/wikipedia/commons/thumb/3/32/Signed_Pong_Cabinet.jpg/440px-Signed_Pong_Cabinet.jpg)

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

[1972 Pong Circuit Map PDF ](https://www.pong-story.com/LAWN_TENNIS.pdf)
* Ball is 4 lines of video signal
* Sounds are played when the ball is struck with a bat, bounces off walls, or when a point is scored
* The original game predates microprocessors and is a hard wired set of logic gates and transistors
* The ball can have 42 distinct velocity vectors or directions and speeds
* Maximum score is either 11 or 15 depending on where the PCB switch was set
* The ball is served from the net area, just to the right of the net. Its vertical velocity value is whatever value it had at the time of the miss when it strikes horizontal blanking. In addition, the direction of the horizontal motion is the direction it was at the time of the miss, so that the ball is served to the player who missed it.

## Development
* Platform: Pico-8
* Language: Lua
* Repository: [Pong.p8](https://github.com/akinlin/Pico/blob/master/pong.p8)

The game begins as an exact replica of the 1972 arcade game, including responsiveness, graphics and animation. The game is overall fairly fluid and relies on simple box and ball collision detection and spin mechanics. In the later challenges the game adds more paddles, enlarges the ball, but for the most part will use the same physics algorithms. This is also a bit of a limitation of Pico-8 and Lua as it isn't suitable for more advance processing.
> ![Gameplay](https://upload.wikimedia.org/wikipedia/commons/6/62/Pong_Game_Test2.gif) 
![Screenshot_20221228_011550](https://user-images.githubusercontent.com/4650788/209788733-1b88bb5f-b2fc-409a-86d7-1afae3868ff3.png)

### Key design aspects to ensure it is a quality replica

Notes from Allen Alcorn's changes
> He divided the paddle into eight segments to change the ball's angle of return. For example, the center segments return the ball at a 90° angle in relation to the paddle, while the outer segments return the ball at smaller angles. He also made the ball accelerate the longer it remained in play; missing the ball reset the speed. Another feature was that the in-game paddles were unable to reach the top of the screen. This was caused by a simple circuit that had an inherent defect. Instead of dedicating time to fixing the defect, Alcorn decided it gave the game more difficulty and helped limit the time the game could be played; he imagined two skilled players being able to play forever otherwise

Phosphor afterglow and horizontal scan line example

![Screen Artifact Examples](http://www.e-basteln.de/img/pong/upscaler_detail.jpg)

### Challenges adapting Pong to PICO-8
* Mimicking paddle controls with keyboard controls
* Replicating the graphical artifacts with a CRT (scanlines, blur)
* Adding Pong AI interactions
* Adapting the 525x800 screen size to the 128x128 PICO-8 size lock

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

### Collision
The game starts out with rectangle to rectangle collision to represent the original arcade machine. As the AI awakens and becomes more intelligent the collision transforms to circle (ball) and polygons. This requires a progressively more complex collision calculation. This may be achieved with a single collision calculation function, but may also be more efficient to have separate functions to handle the different levels of complexity. This need to be explored further.

**Basic Collision - Rect overlapping Rect**
In this case all that needs to be determined is if the ball rect overlaps with any rect collision object. This is a relatively simple determination, but once the overlap is determined the reflection requires a bit more complex logic. The following flow diagrams outlines the goal of collision detection and reflection based on the speed of the moving object, in this case the ball.

![Basic Collision - Rect overlapping Rect  drawio](https://user-images.githubusercontent.com/4650788/221343752-74339a60-5962-41b4-8af2-0376ba146ebe.png)

### Game Class Relationships
[Class Diagram](https://drive.google.com/file/d/10m8-LnTl3KZsYhIZ8uv-d-73zMB_cP55/view?usp=sharing)
![](https://drive.google.com/file/d/10m8-LnTl3KZsYhIZ8uv-d-73zMB_cP55/view?usp=sharing)

### Customizations
Levels are a combination of dialog and customizations to the UI and playing mechanics. Customizations hold all of the settings for the level and are loaded in sequence as the player progresses. A Level Class will hold the reference to the Customization class which will store and control the settings of objects like Ball, Paddle, Table, Win Conditions, etc.

As the player beats levels and unlocks Customization settings, these can become available to enable/disable from a unlocked settings menu.