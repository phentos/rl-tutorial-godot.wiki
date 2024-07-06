# Restrospective
# Progress
- [x] Continue [Part 2](https://selinadev.github.io/06-rogueliketutorial-02/) beginning at the creation of `tile.gd`
- Completed Part 2. Onward to [Part 3](https://selinadev.github.io/07-rogueliketutorial-03/) for [[Day 4]].
# Thoughts
## Helper functions in Godot
While implementing `map_data.gd` I got to the `is_in_bounds` function, which @SelinaDev implemented via a simple set of comparisons. I prefer `clamp`, which does exist in Godot, but I decided to take the moment to also implement `map` and figure out how global helpers get implemented generally. Turns out that's via [autoload singletons](https://docs.godotengine.org/en/stable/tutorials/scripting/singletons_autoload.html). Normally, all script content has to be associated with a class, which in turn is likely attached to a node somewhere -- but its also possible to add a script to the `autoload` section of the *project*. When the functions inside it are `static` they become available everywhere in the project. So I set that via a script I'm calling `Handy`. 
## `Callable`s and higher order functions
I wrote a `map` function, but since my use case at the time was comparing coordinates with bounds I wanted to also write an unpacking map. In Python this would be done with the `*`-operator, but this is technically absent in GDScript; instead, we can use the [`Callable`](https://docs.godotengine.org/en/stable/classes/class_callable.html) type's `callv` method. Alongside this, I also learned that lambda's are done using a `func(a): return a` format, notably deviating from Python by needing the `return` keyword. And thus, I wrote this semi-cursed and fully-over-engineered bound-checker:

```gd
func is_in_bounds(coordinate: Vector2i) -> bool:
  var clamp_assert = func(v, b): return clamp(v, 0, b) == v
  var comparisons = [
    [coordinate.x, width],
    [coordinate.y, height]
  ]

  return false not in Handy.mapv(clamp_assert, comparisons)
```
## Main loop
This part swapped `_process` with `_phyics_process` in the game script in support of a later player camera. The difference is that [physics processing](https://docs.godotengine.org/en/stable/classes/class_node.html#class-node-private-method-physics-process) happens every physics frame with a constant delta, whereas base processing is variable delta every frame.

# Issues
While verifying the bound enforcer, I encountered a false failure when the character ran off the screen. The map extended off the screen because the rendered window was too small to show it:  

<img src="https://github.com/phentos/rl-tutorial-godot/assets/40075433/40242cb8-0ab5-4a93-80d0-f4b34310f57e" width="400" height="300">

<img src="https://github.com/phentos/rl-tutorial-godot/assets/40075433/768d84c7-b4e5-4285-a139-0e0d8dcd977b" width="400" height="300">

I'm not sure how to manage window size and map display, but I think that'll be introduced later so I'll set it aside for now.