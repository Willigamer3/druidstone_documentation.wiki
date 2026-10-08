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
  * [Paths](#paths)
  * [AI](#ai)
* ### ⚙️ Entities & Gameplay
  * [Objects](#objects)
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

## Paths

* `clamp_path(path, mob, [block_flags])` *Clamps the path to maximum movement range of mob and returns the clamped path*
* `dump_path(path)` *???*
* `find_path(map, x1, y1, x2, y2, [size], [target_size], [astar_flags], [block_flags], [ignore_mob], [preferred_edge], [mob], [max_path_length])` *Finds a path between map squares x1,y1 and x2,y2. This is the "low level" path finding function*
> [!NOTE]
> | Parameter | Type | Description
> | :---: | --- | --- |
> | map | map | |
> | x1 | number | |
> | y1 | number | |
> | x2 | number | |
> | y2 | number | |
> | size | number | the size of the mob that needs to squeezed through the path |
> | target_size | number | the size of the target with pivot at x2,y2 |
> | astar_flags | number | see [Astar Flags](https://github.com/Willigamer3/druidstone_documentation/wiki/Flags#astar) |
> | block_flags | number | see blocking related flags from [object flags](https://github.com/Willigamer3/druidstone_documentation/wiki/Flags#object) |
> | ignore_mob | mob | ignore this mob during the path find |
> | preferred_edge | number | direction that defines the edge preference, used for selecting between different equal length paths with mouse. Optional. |
> | mob | mob | the mob that is moving. Optional, but must be specified when using ASTAR_IGNORE_ALLIES, *NEUTRAL, *ENEMIES flags. |
> | max_path_length | number | the maximum move cost to follow |

> ```ruby
>--Returns a number when ASTAR_DISTANCE (total number of steps; not move cost!) is set on; otherwise a an array-like table, where each index contains the x and y coordinates and the table itself the total move cost of the path:
>local path = find_path(...)
>local total_move_cost = path.move_cost
>for i=1,#path do
>    local node = path[i]
>    local x, y = node.x, node.y
>    -- do something with x and y
>end
>```
* `find_path_for_mob(mob, target_x, target_y, target_size, astar_flags, ignore_mob, preferred_edge, max_path_length)` *A convenience function for finding paths for mobs*
* `follow_path(mob, path, adjacent_mode)` *Makes a mob walk along a path. This is rather low-level, but it might be useful in some rare cases in cinematics Prefer `ai_follow_path()` over this when implementing AI for AI controlled mobs, and `move_to` functions when implementing cinematics. Returns true if the mob was able to follow the path through; otherwise false*
* `is_path_blocked(path, mob)` *???*

## AI

* `ai_use_item(mob, item_name)` *???*
* `clear_ai_flag(obj, flag)` *???*
* `get_ai_flag(obj, flag)` *???*
* `get_ai_target(mob)` *???*
* `set_ai_flag(obj, flag)` *???*
* `set_ai_routine(mob, ai_routine)` *???*
* `set_ai_target(mob, target)` *???*

### Iterate Targets
* `ai_advance(mob, targets)` *???*
* `ai_choose_target(mob, max_range, targets)` *???*
* `ai_find_enemies(mob, filter_callback)` *???*
* `ai_find_firing_location(mob, max_range, targets)` *???*
* `ai_melee(mob, item_name, targets)` *???*
* `ai_possess(mob, item_name, targets)` *???*
* `ai_ranged_attack(mob, item_name, targets)` *???*
* `ai_simulate_attack(mob, item_name, target)` *???*
* `ai_sorceress_true_form_acid_bolt(mob, item_name, target_x, target_y)` *???*
* `ai_sorceress_true_form_advance(mob, item_name, targets)` *???*
* `ai_sorceress_true_form_beam_attack(mob, item_name, target_x, target_y)` *???*
* `ai_sorceress_true_form_find_targets(mob, max_range)` *???*
* `ai_sorceress_true_form_melee_attack(mob, item_name, targets)` *???*
* `ai_target_aoe(mob, firing_loc_x, firing_loc_y, aoe_cells, max_range, max_radius, targets)` *???*

### Iterate Move/Path
* `ai_flee(mob)` *???*
* `ai_follow_heroes(mob)` *???*
* `ai_follow_path(mob, path, move_flags)` *???*
* `ai_move(mob, dir, first_move, last_move, move_flags)` *???*
* `ai_move_to(mob, x, y, move_flags)` *???*
* `ai_move_to_cautious(mob, x, y, allowed_damage, hp_margin, astar_flags, move_flags)` *???*
* `ai_simulate_path(mob, path)` *???*
* `ai_sorceress_find_teleport_location(mob, targets, min_jump_dist, preferred_min_dist, preferred_max_dist)` *??

### Operates & Defined Abilities
* `ai_basilisk_petrify(mob, item_name)` *???*
* `ai_boar_charge(mob, item_name)` *???*
* `ai_break_forcefield(mob, item_name)` *???*
* `ai_centipede_poison_attack(mob, item_name)` *???*
* `ai_charm(mob, item_name)` *???*
* `ai_confuse(mob, item_name)` *???*
* `ai_confused(mob)` *???*
* `ai_coppe_steal_spell(mob, item_name)` *???*
* `ai_cure(mob, item_name)` *???*
* `ai_cure_self(mob, item_name)` *???*
* `ai_dark_knight_rally(mob, item_name)` *???*
* `ai_destroy_obstacles(mob, item_name)` *???*
* `ai_dire_wolf_freezing_breath(mob, item_name)` *???*
* `ai_dispel(mob, item_name)` *???*
* `ai_dynamite(mob, item_name)` *???*
* `ai_escape1_turn_off_lightning(mob, item_name)` *???*
* `ai_fire(mob, item_name)` *???*
* `ai_flank(mob, item_name)` *???*
* `ai_forcebolt(mob, item_name)` *???*
* `ai_guard(mob, item_name)` *???*
* `ai_haste_self(mob, item_name)` *???*
* `ai_ice(mob, item_name)` *???*
* `ai_lightning(mob, item_name)` *???*
* `ai_open_door(mob, door_name, unlock_doors)` *???*
* `ai_potion_self(mob, item_name)` *???*
* `ai_protect(mob, item_name)` *???*
* `ai_protect_self(mob, item_name)` *???*
* `ai_shield_self(mob, item_name)` *???*
* `ai_sleep(mob, item_name)` *???*
* `ai_sorceress_forcebolt(mob, item_name)` *???*
* `ai_sorceress_summon(mob, item_name)` *???*
* `ai_sorceress_teleport(mob, item_name)` *???*
* `ai_sorceress_true_form_defend(mob, item_name)` *???*
* `ai_sorceress_true_form_regenerate(mob, item_name)` *???*
* `ai_sorceress_true_form_summon(mob, item_name)` *???*
* `ai_sorceress_true_form_warp_space(mob, item_name)` *???*
* `ai_stalker_phase_in_out(mob, item_name)` *???*
* `ai_stalker_phase_out(mob, item_name)` *???*
* `ai_suffocate(mob, item_name)` *???*
* `ai_void_haunt_boss_raise_undead(mob, item_name)` *???*
* `ai_void_haunt_raise_undead(mob, item_name)` *???*

## Objects

* attach_obj(obj, parent_obj)` *???*
* clear_flag(obj, flag)` *Flips off a flag on the specified object. See [Object Flags](https://github.com/Willigamer3/druidstone_documentation/wiki/Flags#object)*
* destroy(obj)` *Destroys an object from the map*
* detach_object(obj)` *???*
* drop_obj_from_above(obj)` *???*
* find_arch_obj(obj_type)` *Returns the architype definition for object of type `obj_type` if found; otherwise nil*
> ```ruby
>local arch_name = "skeleton_boss"      -- yeah, well, this example aint the best
>local arch = find_arch_obj(arch_name)
>if arch then
>    -- do something
>end
>```
* find_loot_at(map, x, y, loot_type)` *Finds loot object of type loot_type from map square given by x and y. Returns nil if nothing is found. Loot types are declared in object definitions using `loot_item_type`*
* find_named_obj(map, script_name)` *Returns an object with the given script name; nil if the object is not found. Use the Object panel in editor to set the script name*
* find_obj(map, obj_type)` *Returns the first found object of type defined by `obj_type`; nil if no such object is found*
> ```ruby
>local boss = find_obj(map, "skeleton_boss")
>if boss then
>    -- do something with the boss
>end
>```
* find_obj_at(map, obj_type, x, y)` *Returns the first found object of type defined by `obj_type` in map coordinates defined x and y; nil if no such object is found*
> ```ruby
>local boss = find_obj(map, "skeleton_boss")
>if boss then
>    -- do something with the boss
>end
>```
* find_obj_id(map, id)` *Returns the first found object of type defined by ID; nil if no such ID is found*
* get_arch_obj(obj_type)` *Returns the architype definition for object of type `obj_type`. Raises an error if the architype cannot be found*
> ```ruby
>local arch = get_arch_obj("skeleton_boss")
>```
* get_flag(obj, flag)` *Returns true if obj has the flag set on; otherwise false. See [Object Flags](https://github.com/Willigamer3/druidstone_documentation/wiki/Flags#object)*
* get_obj_scale(obj)` *Returns a vector that describes the scaling factor of the object*
* get_world_pos(obj)` *Returns a vector that describes the position of the object in world space*
* get_world_pos_y(obj)` *Returns a number that describes the height of the object, i.e. the Y axis coordinate in world space*
* get_world_rot(obj)` *Returns the rotation matrix for the object*
* get_world_rot_euler(obj)` *Extracts euler angles from the object's rotation matrix*
> ```ruby
>local rot_x, rot_y, rot_z = get_world_rot_euler(obj)
>```
* get_world_rot_z(obj)` *???*
* is_ticker(obj)` *???*
* is_timer(obj)` *???*
* is_trigger(obj)` *???*
* lerp_facing(obj, old_facing, new_facing, t)` *???*
* move_obj(obj, ...)` *Translates an object in world space*
> ```ruby
>move_obj(obj, 0.0, 1.0, 0.0)        -- translate obj 1m along positive Y-axis
>move_obj(obj, vec(0.0, -1.0, 0.0))  -- translate obj 1m along negative Y-axis
>```
* obj_adjacent(obj1, obj2)` *Returns true when objects occupy adjacent cells, i.e. the distance between them is exactly 1 square. Does not take edge blockers into account*
* obj_behind(obj, target_obj)` *???*
* obj_bounds(obj)` *Returns x1, y1, x2, y2 where:*
> [!NOTE]
> x1: the minimum x coordinate occupied by obj
> y1: the minimum y coordinate occupied by obj
> x2: the minimum x coordinate occupied by obj
> y2: the minimum y coordinate occupied by obj
> The object coordinates are clamped within map boundaries.
> ```ruby
>local x1, y1, x2, y2 = obj_bounds(obj)
>```
* obj_bounds2(x, y, w, h, facing)` *Returns x1, y1, x2, y2 where:*
> [!NOTE]
> x1: the minimum x coordinate
> y1: the minimum y coordinate
> x2: the maximum x coordinate
> y2: the maximum y coordinate
> ... of an object with dimensions defined by the parameters.
* obj_closest_point(obj, x, y)` *Returns the point from obj footprint that is closest to x,y*
* obj_distance(obj1, obj2)` *Returns the manhattan distance between obj1 and obj2*
* obj_name(obj)` *???*
* obj_size(obj)` *Returns the width and the height of the given object:*
> ```ruby
>local troll = find_obj(map, "wood_troll")
>if troll then
>    local w,h = obj_size() --> w = 2, h = 2
>    -- ...
>end
>```
* obj_size_rotated(obj)` *Returns the width and the height of the given object in its current facing:*
> ```ruby
>local door_w, door_h = obj_size_rotated(door) --> 1,2 or 2,1 depending on the facing of the door
>```
* obj_size_rotated2(w, h, facing)` *Returns w and h ordered correctly based on facing*
* obj_world_pos(obj, x, y, facing)` *Returns a world space vector that defines the position of the object when position to the specified square and facing. TODO describe coordinate systems somewhere: square <-> world space*
* obj_world_to_map(obj, world_pos)` *Converts a vector in world space to map square coordinates for obj*
* set_facing(obj, facing)` *Orients an object to specified facing. See facings*
* set_facing_towards(obj, x, y)` *Orients an object towards a square defined by x and y. This function prefers diagonals; you may get better results with set_facing + octant*
* set_flag(obj, flag)` *Flips on a flag on the specified object. See [Object Flags](https://github.com/Willigamer3/druidstone_documentation/wiki/Flags#object)*
* set_obj_scale(obj, scale)` *Set scaling for an object*
> ```ruby
>set_obj_scale(obj, 2.0)                 -- uniform scaling
>set_obj_scale(obj, vec(1.0, 2.0, 3.0))  -- non-uniform scaling
>```
* set_obj_scale3(obj, x, y, z)` *Set non-uniform scaling for an object*
* set_pos(obj, x, y, update_transform)` *Translate obj into map square defined by x and y. Set update_transform to false to prevent the object's world transform from being updated*
* set_world_pos(obj, pos)` *Translate obj to a position in world space defined by the vector pos. This updates the world transform for the root node of the object; the map square coordinates are left untouched*
* set_world_pos3(obj, x, y, z)` *Translate obj to a position in world space defined by the x, y and z parameters.This updates the world transform for the root node of the object; the map square coordinates are left untouched*
* set_world_pos_y(obj, y)` *Translate obj to the specified y coordinate in world space. This updates the world transform for the root node of the object; the map square coordinates are left untouched*
* set_world_rot(obj, mat)` *Rotate obj by mat*
> ```ruby
>set_world_rot(obj, mat.look_at(vec(1.0, 2.0, 3.0)))
>```
* set_world_rot_euler(obj, x, y, z)` *Rotate obj using euler angles given by x-, y-, and z-parameters*
* shake_obj(obj, intensity, duration)` *???*
* shatter_forcefield(obj)` *???*
* spawn(obj_type, [map], [x], [y], [facing], [id], [respawn_obj], [spawn_flags])` *Spawns an object and returns the new instance*
> ```ruby
>local skelly1 = spawn("skeleton")    -- spawn a skeleton next to the active hero
>local skelly2 = spawn("skeleton", map, some_x, some_y)  -- spawn skeleton on map at some_x, some_y
>```
* spawn_at_obj(obj_type, obj)` *Spawns and returns an object of type obj_type in the square occupied by obj
* wait_drop_obj(map)` *???*
* close_door(obj)` *???*
* close_door_async(obj)` *???*
* close_portcullis(obj)` *???*
* close_portcullis_async(obj)` *???*
* open_door(obj)` *???*
* open_door_async(obj)` *???*
* open_door_instant(obj)` *???*
* toggle_door(obj)` *???*
* toggle_door_async(obj)` *???*