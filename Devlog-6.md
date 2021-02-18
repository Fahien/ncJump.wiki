It is finally come the time to add enemies to the game, and that translates to _factories_!

# Factories

An enemy is just another kind of entity, which is the reason the pushed me towards implementing a class which sole responsibility is to create entities: the `EntityFactory`. This factory contains a list of entity _prototypes_ which can selected from the editor and placed into the scene. Under the hood, the prototype is cloned, the clone's is moved at mouse position, and it is added to the entities of the map.

[Video of mushrooms placed on the map]

At this point I realized that every clone was duplicating textures, which is something that could and should be avoided, so I introduced another factory: the `GraphicsFactory`. The responsibility of this class is to maintain a list of textures which can be referenced by multiple _graphics components_, as well as to create any kind of sprite which makes use of one of those textures.

# Commands

Once I had an enemies in the scene, I began wondering how to make them move. Reusing the state component of the main character sounded OK to me, but so far its movement logic was just checking the input from the gamepad or the keyboard, which meant that player's input would end up moving the main character together with all the enemies. Decoupling was the solution.

```
Input -> MoveCommand -> StateComponent
```

I removed the dependency to the input from the state component, and I introduced the concept of commands. For simplicity, I will just focus on the `MoveCommand`. The state component now is just listening for move commands and, when they are issued, the component inspects the values it holds and updates its state accordingly. Move commands, and possibly other kinds of commands, can be issued by any source: player input, in-game console, scripts, and so on.

# Scripts

Other engines call these kinds of object _behaviors_, I prefer to stick with the technical term: Script. With this you can indeed model behaviors of entities, like a wandering behavior that I had in mind for my first class of enemies. Ideally it might also be written with a scripting language, like LUA which is supported by the nCine, but it is something I will explore in the future.

I wrote down a couple of line for the wandering behavior which should just move the entity to the right or to the left until an obstacle is encountered, and then it should turn back and continue as a loop. The result is quite interesting, but I believe it can be further improved.

[Video of mushrooms moving all over the place] 