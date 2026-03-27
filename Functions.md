Functions category lists :
* ### 🧩 Main
  * [General Utilities](https://github.com/Willigamer3/druidstone_documentation/wiki/Functions#general-utilities)
  * Game State
  * Campaign
* ### 🗺️ Map & Level
  * Map Markers
  * Directions
  * World Map
* ### 🔄 Iterators
  * Cell Iterators
  * AoE Iterators
* ### 🧠 Pathfinding
  * Paths
  * AI
* ### ⚙️ Entities & Gameplay
  * Objects
  * Mobs
  * Spawners and Reinforcements
  * Heroes
  * Inventories
  * Cards
  * Implementing Abilities
* ### 🏕️​ Rendering & Visual
  * Models
  * Lights
  * Particles
  * Animations
  * Effects
* ### 🎥 Interface
  * Map Markers
  * GUI
  * Input
  * Camera
  * Audio

--Manipulation--
--Others (need to be clasified)--

***
## General Utilities

* `bool2str(value)` *???*
* `check_bits(value, bits)` *Returns true when value has any of the bits defined by bits set to 1; otherwise false*
>     assert(check_bits(3, 2))
* `clear_bits(value, bits)` *Returns value with all bits defined by bits set to 0*
>     assert(clear_bits(3, 2) == 1)
* `delay(ms)` *Blocks for ms milliseconds while keeping the game loop running*
* `delay_call(f, ...)` *Provide a lambda to be executed later. E.g. counter-attacks are delayed until the previous action has been completed*
>     function counter_attack(target, attacker)
>         -- ...
>     end
>     
>     delay_call(counter_attack, target, attacker)
* `delay_frames(frames)` *Blocks for a duration defined by frames while keeping the game loop running. The function blocks does not actually count frames, but instead how long the frames would be shown at 60 FPS*
* `delta_time()` *Gets a number that specifies in seconds how much the time was advanced in the beginning of the frame. May differ from the wall clock due to the time multiplier. See `get_time_multiplier`*
* `distance(x1, y1, x2, y2)` *Returns the manhattan distance between two map squares defined by the parameters. Does not take any kind of map blockers into account*
* `distance_along_axis(x1, y1, x2, y2, dir)` *Returns the signed distance between two map squares along given direction*
* `distance_point_rectangle(x, y, rx, ry, rw, rh)` *Returns the shortest distance between a point and a rectangle*
* `distance_rectangle_rectangle(x1, y1, w1, h1, x2, y2, w2, h2)` *Returns the shortest distance between two rectangles*
* `get_time_multiplier()` *Returns the current time multiplier, which is usually 1. When the work for a new frame is started by the game, the current time returned by time() is advanced by the wall clock difference from last frame multiplied by the time multiplier*
* `iff(cond, a, b)` *Returns a if cond is true; otherwise b*
* `handle_text_substitutions(text)` *???*
* `hex32str(x)`	*???*
* `random_range(range)` *???*
* `register_hook(obj, event, callback, [check_validity])` *Registers a hook programmatically*
>     param				description
>     obj	
>     event				the name of the hook
>     callback			the name of the callback as defined in the level script
>     check_validity	    When set to true, shows a warning if there is no such callback in the level script. Defaults to true
>     -- A partial example from the Arken Temple
>     nuala_escaped = false
>     nuala_killed = false
>     
>     function on_init_map(map)
>         local nuala = find_obj(map, "nuala")
>         register_hook(nuala, "on_post_damage", "on_nuala_damaged")
>     end
>     
>     function on_escape_from_battle(mob)
>         if mob.arch.name == "nuala" then nuala_escaped = true end
>     end
>     
>     function on_nuala_damaged(mob, damage, damage_type)
>         -- called after nuala has been damaged; check if nuala is dead
>         if mob.hp == 0 and not nuala_escaped then
>             -- delay the call to flip the bit after the game is ready for action
>             delay_call(function() nuala_killed = true end)
>         end
>     end
>     
>     function on_draw_objectives(map, ctx)
>         local status
>         if nuala_escaped then status = true end
>         if nuala_killed then status = false end
>         ctx.objective("protect_nuala", "Protect Nuala", status)
>         -- ...
>     end
* `remove_hook(obj, event)` *Removes a hook from an event programmatically*
* `set_bits(value, bits)` *Returns value with bits defined by bits set to 1*
>     assert(set_bits(4, 7) == 7)
* `set_time_multiplier(time_mult)` *Sets the current time multiplier, which is usually 1. When the work for a new frame is started by the game, the current time returned by `time()` is advanced by the wall clock difference from last frame multiplied by the time multiplier*
* `shuffle_table(t, rng)` *???*
* `table_random(t)` *Returns an item from a random index of the array-like t. Returns nil for map-like tables*
* `time()` *Returns the number of seconds elapsed since the game was started in game time. When the work for a new frame is started by the game, the time is advanced by the wall clock difference from last frame multiplied by the time multiplier*
* `ui_name(what)` *Converts various game objects into a string that you can show on the user interface*
* `unpack_xy(i, width)`	*Extracts x- and y-coordinates from a "packed" number:*
>     local packed_coordinate = (mob.y * map.width) + mob.x
>     
>     -- use the packed coordinate e.g. as a hash map key:
>     locations[packed_coordinate] = true
>     -- ...
>     for xy in pairs(locations) do
>         local x, y = unpack_xy(xy, map.width)
>         -- do something
>     end