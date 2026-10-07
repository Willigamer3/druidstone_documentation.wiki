Functions category lists :
* ### 🧩 Main
  * [General Utilities](#general-utilities)
  * [Game State](#game-state)
  * [World Map](#world-map)
  * [Campaign and Missions](#campaign-and-missions)
* ### 🗺️ Map & Level
  * Directions
* ### 🔄 Iterators
  * [Cell Iterators](#cell-iterators)
  * [AoE Iterators](#aoe-iterators)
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
```ruby
assert(check_bits(3, 2))
```
* `clear_bits(value, bits)` *Returns value with all bits defined by bits set to 0*
```ruby
assert(clear_bits(3, 2) == 1)
```
* `delay(ms)` *Blocks for ms milliseconds while keeping the game loop running*
* `delay_call(f, ...)` *Provide a lambda to be executed later. E.g. counter-attacks are delayed until the previous action has been completed*
```ruby
function counter_attack(target, attacker)
    -- ...
end
delay_call(counter_attack, target, attacker)
```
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
* `register_hook(obj, event, callback, [check_validity])` *Registers a hook programmatically*\
| Param | Description |
| :---: | --- |
| obj | the name of the object |
| event | the name of the hook |
| callback | the name of the callback as defined in the level script |
| check_validity | When set to `true`, shows a warning if there is no such callback in the level script. Defaults to true |
```ruby
-- A partial example from the Arken Temple
nuala_escaped = false
nuala_killed = false

function on_init_map(map)
    local nuala = find_obj(map, "nuala")
    register_hook(nuala, "on_post_damage", "on_nuala_damaged")
end

function on_escape_from_battle(mob)
    if mob.arch.name == "nuala" then nuala_escaped = true end
end

function on_nuala_damaged(mob, damage, damage_type)
     -- called after nuala has been damaged; check if nuala is dead
     if mob.hp == 0 and not nuala_escaped then
          -- delay the call to flip the bit after the game is ready for action
          delay_call(function() nuala_killed = true end)
     end
end

function on_draw_objectives(map, ctx)
     local status
     if nuala_escaped then status = true end
     if nuala_killed then status = false end
     ctx.objective("protect_nuala", "Protect Nuala", status)
     -- ...
end
```
* `remove_hook(obj, event)` *Removes a hook from an event programmatically*
* `set_bits(value, bits)` *Returns value with bits defined by bits set to 1*
```ruby
assert(set_bits(4, 7) == 7)
```
* `set_time_multiplier(time_mult)` *Sets the current time multiplier, which is usually 1. When the work for a new frame is started by the game, the current time returned by `time()` is advanced by the wall clock difference from last frame multiplied by the time multiplier*
* `shuffle_table(t, rng)` *???*
* `table_random(t)` *Returns an item from a random index of the array-like t. Returns nil for map-like tables*
* `time()` *Returns the number of seconds elapsed since the game was started in game time. When the work for a new frame is started by the game, the time is advanced by the wall clock difference from last frame multiplied by the time multiplier*
* `ui_name(what)` *Converts various game objects into a string that you can show on the user interface*
* `unpack_xy(i, width)`	*Extracts x- and y-coordinates from a "packed" number:*
```ruby
local packed_coordinate = (mob.y * map.width) + mob.x

-- use the packed coordinate e.g. as a hash map key:
locations[packed_coordinate] = true
-- ...
for xy in pairs(locations) do
     local x, y = unpack_xy(xy, map.width)
     -- do something
end
```

## Game State

* `apply_darkness_to_map(map, animated, switch_music)` *???*
* `clear_darkness_from_map(map, animated)` *???*
* `clear_game_flag(flag)` *???*
* `clear_story_event(flag)` *???*
* `fade_room(map, room, show)` *???*
* `find_persistent_hero_state(name)` *???*
* `gain_xp(hero_state, amount)` *???*
* `get_enabled_hero_count()` *???*
* `get_persistent_hero_state(name)` *???*
* `get_game_flag(flag)` *???*
* `get_registry(key)` *Retrieves a value from the persistent hashmap using the unique key. Returns nil if not defined. See also `set_registry`*
* `get_story_event(flag)` *???*
* `get_total_ability_uses(hero_state, ability_name, add_power_bonuses)` *???*
* `get_xp_for_next_level(current_level)` *???*
* `reveal_map(map, show)` *???*
* `reveal_room(map, room_number, show)` *???*
* `set_game_flag(flag)` *???*
* `set_registry(key)` *Stores a value to a persistent hashmap. Useful for storing mod specific state to savegames.*
> [!NOTE]
> | Parameter | Type | Description |
> | :---: | --- | --- |
> | key | string | a unique key for the value |
> | value | nil, number, string, boolean or table | cyclic tables not supported! |
* `set_story_event(flag)` *???*

## World Map

* `is_main_menu_map(map)` *???*
* `hide_site(map, site_name, hide)` *Hides a site on the world map; it cannot be viewed, nor can it be clicked for the missions window*
* `reveal_site(map, site_name)` *Show a site on the world map. Generally used if the site has been previously hidden*
* `get_site_ui_name(site)` *???*
* `world_to_map(map, world_pos)` *???*

## Campaign and Missions

* `complete_bonus_objective(mission_name, objective_id)` *???*
* `complete_mission(difficulty, mission_name)` *???*
* `find_mission(mission_name)` *???*
* `get_campaign(name)` *???*
* `get_current_campaign()` *???*
* `get_current_mission()` *???*
* `get_mission(mission_name)` *???*
* `get_mission_completed_count(mission_name)` *???*
* `get_mission_rating(site_name, envs)` *???*
* `get_mission_rewards_formatted(mission_name, dummy_map, env)` *???*
* `is_bonus_objective_completed(mission_name, objective_id)` *???*
* `is_main_campaign_mission(mission_name)` *???*
* `is_mission_available(mission_name)` *???*
* `is_mission_completed(mission_name)` *???*
* `is_mission_completed2(mission_name, difficulty)` *???*
* `is_mission_locked(mission_name)` *???*
* `mark_completed_objectives(map)` *???*
* `request_end_battle(status, end_flags)` *???*
* `request_unlock_mission(mission_name)` *???*
* `show_mission_briefing_dialog(ctx, site)` *???*
* `site_completed(map, site_name, ctx)` *???*
* `start_mission(mission_name, ...)` *???*
* `uncomplete_mission(difficulty, mission_name)` *???*
* `unlock_mission(mission_name)` *???*

***
## Cell Iterators
* `all_map_objs(map)` *Iterates through all map objects*
> ```ruby
>for index,obj in all_map_objs(map) do
>    -- do something with the object
>end
>```
* `adjacent_cells(map, x, y, [num_neighbours])` *Iterates through all adjacent cells of a map square defined by x and y. num_neighbours must be 4 or 8 (default)*
> ```ruby
>for dir, x, y in adjacent_cells(map, x, y) do
>    -- do something
>end
>```
* `adjacent_cells_for_mob(mob)` *Iterates through all adjacent cells of a mob*
> ```ruby
>for packed_coord, x, y in adjacent_cells_for_mob(mob) do
>    -- do something
>end
>```
* `map_cells(map)` *Iterates through all map cells*
> ```ruby
>for x, y in map_cells(map) do
>    -- do something
>end
>```
* `map_mobs(map)` *Iterates through all mobs on the map*
> ```ruby
>for index, mob in map_mobs(map) do
>    -- do something with the mob
>end
>```
* `map_objs_at(map, x, y)` *Iterates through all objects in the map square specified by x and y*
> ```ruby
>for index, obj in map_objs_at(map, x, y) do
>    -- do something
>end
>```
* `random_map_cells(map)` *Iterates through all map cells in random order*
> ```ruby
>for x, y in random_map_cells(map) do
>    -- do something
>end
>```

## AoE Iterators
* `aoe_blast_cells(map, x, y)` *???*
* `aoe_blast_cells_with_radius(map, x, y, radius, square)` *???*
* `aoe_cone_cells(map, origin_x, origin_y, target_x, target_y, range, block_flags)` *???*
* `aoe_ice_cells(map, x, y)` *???*
* `aoe_line_cells(map, x1, y1, x2, y2)` *???*
* `aoe_move_sweep(mob)` *???*
* `aoe_single_cell(map, x, y)` *???*