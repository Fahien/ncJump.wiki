Last month I decided to work on [ncJump](https://github.com/Fahien/ncJump), a project with a new engine: [nCine](https://github.com/nCine/nCine), an open-source C++ framework for 2D games developed by [@encelo](https://github.com/encelo).

Some time ago, a bunch of members of the [GameLoop](https://gameloop.it) community followed [CS50's introduction to game development](https://cs50.harvard.edu/games/2018/), and I though the sequence of games presented in this course could give me a good insight on what kind of game to create.

A couple of developers have already made or started to make the first few games listed by that course. There is [a Pong clone](https://github.com/nCine/ncPong) made by @encelo, a Flappy Bird clone made by [@Vasile](https://github.com/Vasile-Peste), and a Breakout clone under development by [@mat3](). I opted for a Super Mario Bros clone.

The idea was to follow the steps of [CS50's lecture 4](https://cs50.harvard.edu/games/2018/weeks/4/) by using nCine instead of [Love2D](https://love2d.org/).

Some steps are required in order to start developing a game, but luckily everything you need to know is documented on the [nCine download web-page](https://ncine.github.io/download/). I installed nCine, cloned [ncTemplate](https://github.com/nCine/ncTemplate), and started working on top of it.

## Writing down some code

The main thing to consider from a software design perspective is that I renamed `MyEventHandler` to `JumpHandler` and introduced a `Game` class. While `JumpHandler` acts as a bridge between the game and the engine, `Game` is the nucleus of the project and it is responsible for the lifetimes of its objects and the logic of the application.

Then I proceeded implementing an `Entity` class following the idea of an [Entity component system](https://en.wikipedia.org/wiki/Entity_component_system). The entity can have components like a graphics sprite, a finite state machine, or a body for physics and collisions.

A GUI is mandatory to quickly iterate on new elements as they are added to the game, both to have a visual feedback when debugging is needed and to tweak all sort of values and configurations at run-time. For this, I introduced an `Editor` class, which makes an heavy use of [@ocornut](https://github.com/ocornut)'s [Dear ImGui](https://github.com/ocornut/imgui), also provided directly by nCine.

[Box2D](https://box2d.org/) is my choice for 2D physics and collisions. It is made by [@erincatto](https://github.com/erincatto) and it is very easy to use.

I spent the last weeks implementing some key Entity states: idle, move, jump, and fall. In my opinion they are the foundations of the whole gameplay and I believe the result is good enough to move on to the next steps, but for those you will need to wait for the next devlog, so stay tuned!