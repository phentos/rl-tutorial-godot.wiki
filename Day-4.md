# Retrospective
A lot was added on [[Day 3]], so I'll definitely be reviewing the project structure to start. One thing I wasn't strong on was how the map tiles were being placed relative to the viewport. Since we're using flat tile array indexing, the current (temporary) approach to placing walls (via `for x in range(30, 34):` inside the `_setup_tiles` function of `map_data.gd`) is basically impossible to intuit. @SelinaDev discussed this decision at some length, but I do miss the strength of a nested list setup (e.g. `tiles[x][y]`) where the accessor is also a representation of the grid position a la row/col. Internally the grid position `Vector2i` have that information, so I may want to refactor down the road to more explicitly use that representation, depending on how map generation progresses.

# Progress
- [x] Don't forget review ^
- [ ] Begin [Part 3](https://selinadev.github.io/07-rogueliketutorial-03/)
# Thoughts
# Issues