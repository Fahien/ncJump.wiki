Here is a new devlog with some new exciting stuff.

## Push and pull

Dynamic entities have been added to the game, and they can be pushed and pulled around the scene. This meant that new states should be added to characters, _push_ and _pull_ indeed.

The _push_ state is enabled when a character is trying to move and finds an obstacle either on its left or its right, quite easy to implement. Obstacles in the four directions (up, right, down, left) are collected after the physics system update by checking for physics body collisions and the normal of contact points. In addition, some [bitflags](https://en.wikipedia.org/wiki/Bit_field) are set which tell whether there are obstacles in any of the four directions.

The _pull_ state is enabled when the player press the `x` button and there is a dynamic obstacle, which is checked by querying the type of the obstacle's physics body. When the conditions are met, a [distance joint](https://box2d.org/documentation/md__d_1__git_hub_box2d_docs_dynamics.html#autotoc_md85) is created between the character and the dynamic entity to make sure that, when the character moves, the distance between the to bodies remains the same, effectively giving the ability to the character to carry around the entity. Of course, the joint is destroyed when exiting from the pull state.

[Video of push or pull]

## Data submodule

A [git submodule](https://git-scm.com/book/en/v2/Git-Tools-Submodules) has been added to the repository under the `data/` directory, pointing to [Fahien/ncJump-data](https://github.com/Fahien/ncJump-data). There you could find the latest assets of the game: configurations, game maps, tile sets, and animations.

## A better editor

Many improvements have been added to the in-game editor: a  main menu bar at the top for choosing a placing mode between _tile_ and _entity_, changing the opacity of certain elements of the scene according to the current mode for an immediate visual feedback; a config window to tweak all sort of values not directly related to the gameplay, like the size of the window, the scale of the scene or the UI, the offset of the camera to move around the scene without necessarily moving the character.

[Video of tooling]

## Conclusions

These updates can already be found on the master branch, but as an anticipation the more curious of you can try lurking into the [enemies branch](https://github.com/Fahien/ncJump/tree/enemies).

A bit thanks to @encelo which is looking into the [project CI](https://github.com/Fahien/ncJump/tree/fix-ci) to make [things like this](https://ncine.github.io/ncjump/) possible (bug alert!).