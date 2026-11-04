Here is a list of all the functions that can be used to define new assets in the mod_main.lua file :
* [Map World](#map-world)
* [Textures](#textures)
* [Objects](#objects)
* [Audio](#audio)
* [Others](#others)

***
## Map World
### def_site(def)
*Declares a new site. After declaration, the site needs to visualized on the world map using global `hook on_enter_world_map`.*
* **name**
* **ui_name**
> ```ruby
>-- define a new site on the world map
>def_site{
>	name = "testmod.test_site",
>	ui_name = "O'Mighty Site of Testing",
>}
>
>-- make alterations to the world map
>register_global_hook("on_enter_world_map", function(map)
>	local site = spawn("map_herb_plant", map, 0, 0, 0)
>	register_named_obj(map, site, "testmod.test_site")
>	set_world_pos3(site, 103.9435, 1.2914, -129.9235)
>	set_world_rot_euler(site, 0.0, math.rad(39,4243), 0.0)
>	set_obj_scale3(site, 0.45, 0.45, 0.45)
>end)
>```

### def_mission(def)
*Declares a new mission*
* **name**
* **ui_name**
* **site**
* **level_filename**
* **letter_text**
* **next_mission**
* **locked**
* **loot**
> ```ruby
>def_mission{
>	name = "testmod.test",
>	site = "testmod.test_site",
>	ui_name = "Test Mission",
>	level_filename = "mod_data/levels/test.level",
>	letter_text =
>		"From: The devs\n" ..
>		"To: To all modders\n" ..
>		"Subject: Welcome!\n\n" ..
>		"Welcome to modding Druidstone! We hope to see lots of cool mods in the coming months.",
>	locked = false,
>	loot = { "testmod.shovel", "testmod.t_shirt", "testmod.necklace" },	-- contents of the loot box
>}
>```

> [!NOTE]
> If you want to create several missions on your site, use `next_mission` so that you can add missions one after the other and link them together:
>```ruby
>def_mission{
>	name = "$mod.first_mission", 
>	site = "$mod.globally_defined_site",
>	ui_name = "Surface",
>	level_filename = "mod_data/levels/surface.level",
>	letter_text = "From: XXX\n" ..
>	"To: YYY\n" ..
>	"Subject: Druidstone modders are being stored underground.\n\n" ..
>	"Thats why no mew mods!!!",
>	next_mission = "$mod.second_mission",
>	locked = false,
>}
>
>def_mission{
>	name = "$mod.second_mission",
>	site = "$mod.globally_defined_site",
>	ui_name = "Modders Prison",
>	level_filename = "mod_data/levels/modders_prison.level", 
>	next_mission = "you get it, right?",
>	locked = false,
>}
>```

> [!TIP]
> You can also create a table within the letter so that you can generate multiple pages, enabling you to create longer texts:
>```ruby
>letter_text = {
>	"Subject: Let's introduce some pages!\n\n" ..
>	"Hello, i'm the 1st page!", "I'm the 2nd page now! get it?"
>}
>```

### def_campaign(def)
*Declares a new campaign*
> [!WARNING]
> This define asset is incomplete due to lack of documentation.

## Textures
### def_material(def)
* name
* diffuse_texture
* specular_texture
* normal_texture
* emissive_texture
* blend_mode
* shader
* double_sided
* emissive


### def_shader(def)
> [!WARNING]
> This define asset is incomplete due to lack of documentation.

### def_texture(filename, format)
> [!WARNING]
> This define asset is incomplete due to lack of documentation.

### def_texture_array(filename, width, height, array_size, format)
> [!WARNING]
> This define asset is incomplete due to lack of documentation.

### def_swipe(name, material, speed)
> [!WARNING]
> This define asset is incomplete due to lack of documentation.

## Objects
### def_object(desc, aux, remember)

### def_mob(def)

### def_particles(def)

### def_breakable(name, spawn_on_death, hp, flags)

### def_anim_events(filename, ...)

## Audio
### def_audio_stream(name, filename, volume, loop_start_sec, loop_end_sec)

### def_sound(name, filename, volume, pitch, pitch_random)

## Others
### def_card(def)

### def_gui_element(name, format)

### def_edit_tool(def)

### clone_object(desc)

### def_aux(desc)

### def_aux_card(defs)