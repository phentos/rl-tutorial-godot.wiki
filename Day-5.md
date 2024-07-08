# Retrospective
First look, I noticed that we `remove_child(camera)` then `player.add_child(camera)`. The `$Camera2D` is owned by the root `Game` initially and the player has to be instantiated, so it gets reattached. I'm not sure why the camera is pre-existing though, aside from the apparent convenience of setting zoom to 2 permanently via the node.

I reviewed the map generation and decided not to fuss with it.

# Progress
- [x] Review map generation
- [x] Finished [Part 4](https://selinadev.github.io/08-rogueliketutorial-04/)
- Starting [Part 5](https://selinadev.github.io/09-rogueliketutorial-05/) on [[Day 6]].
# Thoughts
# Issues