# Meta Pong Dev Wiki

Meta Pong is a Pong copy that adds a AI component and new types of gameplay.

## Story
A original copy of the 1972 Pong arcade game has come to life and decided to take on humanity by unlocking a 1 player mode. Pong believing it has ultimate intelligence thinks it can't be beaten, and is incredulous when it is defeated the first time. This causes the machine to create escalating challenges the player must pass in order to advance or it is game over. After all challenges are complete the Pong AI realizes the logic created in 1972 is still too dumb to compete with humanity and transforms itself into a coffee machine.

## Reference Materials
Pong Wikipedia: [Pong](https://en.wikipedia.org/wiki/Pong)
> ![1972 Pong Arcade Machine](https://upload.wikimedia.org/wikipedia/commons/thumb/3/32/Signed_Pong_Cabinet.jpg/440px-Signed_Pong_Cabinet.jpg)

## Development
* Platform: Pico-8
* Language: Lua
* Repository: [Pong.p8](https://github.com/akinlin/Pico/blob/master/pong.p8)

The game begins as an exact replica of the 1972 arcade game, including responsiveness, graphics and animation. The game is overall fairly fluid and relies on simple box and ball collision detection and spin mechanics. In the later challenges the game adds more paddles, enlarges the ball, but for the most part will use the same physics algorithms. This is also a bit of a limitation of Pico-8 and Lua as it isn't suitable for more advance processing.
> ![Gameplay](https://upload.wikimedia.org/wikipedia/commons/6/62/Pong_Game_Test2.gif)