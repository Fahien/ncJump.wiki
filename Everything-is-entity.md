An important consideration is that everything is an entity. Characters are entities, tiles are entities, triggers are entities, and so on. So how do you distinguish between them? Every entity can have multiple components, whether it is an image or a state machine or a physics body. In this devlog we are going to explore the various components needed for the second iteration of the ncJump development.

| component | optional |
|-|-|
| Transform | no |
| Graphics | yes |
| Physics | yes |
| State | yes |