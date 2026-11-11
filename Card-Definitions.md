The cards in Druidstone are interface elements within a vast set of features for heroes. There are several types, including items (weapons, accessories) and abilities (spells, buffs), Druidstone doesn't have any items or spells components/references to its global definition, but is added directly to the card table initially defined by the modding support. Each card name consists of stat bonuses, abilities or skills; each ability added or created automatically generates an information box slot on the card when it is rendered in the game (or an action icon during battle). Vanilla cards have limited abilities, in order to keep a "fair" balance in gameplay between the number/power of your heroes actions and those of your enemies.

> [!NOTE]
> On vanilla cards, the number of slots/abilities ranges from 1 to 3 (you can of course, add as many abilities as you wish; however, if you create more than 3 abilities, the game will display the subsequent slots incorrectly and cause them to extend beyond the card’s frame, as it wasn't designed for this – furthermore, it would be completely nonsensical to have more than 3 abilities, as this would make your card too powerful to be honnest).

> [!TIP]
> Feel free to take inspiration from existing vanilla card definitions, about their concepts but also the number of abilities/slots:
> * <ins>Abilities:</ins> 1-3 slots
> * <ins>Items:</ins> 1-2 slots
> * <ins>Passive:</ins> 1 slot

***
### Every Cards Def
* **name**: *the name of the object to define or replace*
* **item_icon**: *number of icon index in the texture atlas (between 0-180 if vanilla icon)*
* **icon_texture**: *(optional) filename of the icon atlas. Icons are 85×85 and the width and height of the atlas must be multiple of icon size*
> [!IMPORTANT]
> Use the `load_texture()` source code to enable the icon to be displayed: E.g. `load_texture("mod_data/textures/your_atlas_items.png", "rgba8")`
* **flags**: *view [Item Flags (IF)](https://github.com/Willigamer3/druidstone_documentation/wiki/Flags#item)*
* **powers**: *(optional) view Power Def*
* **description**: *(optional) basic description when you see the card*
* **description_focused**: *(optional) new special description below when you use "Focus" action*
* **can_use_item = function(mob, item_name)**: *(optional) refers a function before use the card*
* **can_cancel_item = function(mob, item_name)**: *(optional) refers a function before cancel an effect*
* **on_use_item = function(mob, item_name, target_x, target_y)**: *(optional) refers a function when you use the card*
* **on_init_equipment = function(mob)**: *(optional) refers a function at the beginning of the battle*
```ruby
-- lantern weapon source code
on_init_equipment = function(mob)
    -- special case: can't attack with the lantern
    if get_weapon(mob) == "lantern" then
        set_mob_flag(mob, MF_NO_MELEE)
    end
    remove_inventory(mob.inventory, "lantern")
end,
```

### def_ability(desc)
Abilities are a variety of actions, which may include attacks, healing, buffs, move, and more. They can also be assigned to the skill slots of your heroes on the world map.
* **ability_type**: *`r` = red (attack), `g` = green (healing, buffs), `b` = blue (moving, extras, misc)*
* **damage**: *(optional) `w` = use weapon's damage, `b` = use base damage from mob definition or custom damage*
* **range**: *(optional)*
* **require_melee_weapon**: *(optional) true or false*
* **require_ranged_weapon**: *(optional) true or false*
* **cooldown**: *(optional) increases the rate of use (per round)*
* **damage_modifier**: *(optional) increases one time the initial attack*
* **inflict**: *(optional) view [Conditions (C)](https://github.com/Willigamer3/druidstone_documentation/wiki/Flags#condition)*
* **damage_type**: *(optional) view [Damage Types (DT)](https://github.com/Willigamer3/druidstone_documentation/wiki/Flags#damage-types)*
* **damage_flags**: *(optional) view [Damage Flags (DF)](https://github.com/Willigamer3/druidstone_documentation/wiki/Flags#damage)*
* **duration**: *(optional) increases the effect duration (per round)*
* **projectile_type**: *(optional) define spell/object to throw*
* **attack_sound**: *(optional) `swing` or `throw` or `bow` or `hand_crossbow` or `$default` (often for basic attack)*
* **attack_anim_right**: *(optional)*
* **attack_anim_left**: *(optional)*

### def_passive(desc)
Passive cards are permanent bonuses for your hero, they are usually unlocked when your hero level up.

### def_weapon(desc)
Weapons are equipped in the left and right hand slots of your inventory; some weapons require only one hand slot to be used, whilst some require both hands. The damage value is the card’s main attribute; attacks made with the equipped weapon are automatically added to your action list.
* **damage**: *define the power attack*
* **range**: *define the target range in squares for ranged weapons (per square)*
> [!IMPORTANT]
> If you have a ranged melee weapon such like a spear, use the item flag `IF_SPEAR` instead
* **weapon_type**: *`melee` or `ranged`*
* **damage_type**: *view [Damage Types (DT)](https://github.com/Willigamer3/druidstone_documentation/wiki/Flags#damage-types)*
* **anim_set**: *1 = light weapon anim, 2 = staff anim, 3 = bow anim, 4 = heavy weapon anim, 5 = crossbow anim?, 6 = spear anim*
* **attack_sound**: *`swing` or `throw` or `bow` or `hand_crossbow` or `$default` (often for basic attack)*
* **price**: *purchase of the item from the merchant*
* **card_style**: *(optional) "text_box", the name of the power-effect becomes the description instead. Takes up all the space on the card*
* **attack_anim_right**: *(optional)*
* **attack_anim_left**: *(optional)*

### def_armor(desc)
They take up the armor slot in the inventory. Some armor can only be equiped by specific heroes. The health value is the card’s main attribute.
* **armor_health_bonus**: *initial health benefit*
* **price**: *purchase of the item from the merchant*
* **card_style**: *(optional) `text_box`, the name of the power-effect becomes the description instead. Takes up all the space on the card*

### def_accessory(desc)
They take up the accessory slot in the inventory.
* **price**: *purchase of the item from the merchant*
* **range**: (optional) *Range of use during actions such like summons (per square)*
* **card_style**: *(optional) `text_box`, the name of the power-effect becomes the description instead. Takes up all the space on the card*

### def_consumable(desc)
Consumable items are usually found in chests or are used for quests. They don't have specific slots in the inventory as they can only be used during battle.
* **damage**: *(optional) define power attack if needed*
* **range**: *(optional) define range of use if needed (per square)*
* **damage_type**: *(optional) view [Damage Types (DT)](https://github.com/Willigamer3/druidstone_documentation/wiki/Flags#damage-types)*
* **damage_flags**: *(optional) view [Damage Flags (DF)](https://github.com/Willigamer3/druidstone_documentation/wiki/Flags#damage)*

***
## Power Def
Modding custom cards also allows you to create your own effects and abilities by defining them from scratch. Some of these may also allow you to increase a bonus or gain an extra use action card(s).

<ins>Custom Define:</ins>
* **id**: *name of your power ability (can be used for call a function)*
* **name**: *Ui name or quick description*
* **cost**: *(optional) requirement gems (you cannot make cumulative power increase requires)*
* **leech_kill**: *(optional) heals when you kill an enemy*
* **leech**: *(optional) heals when you hit an enemy*
* **tooltip**: *(optional) `%card` or description*
* **damage_flags**: *(optional) view [Damage Flags (DF)](https://github.com/Willigamer3/druidstone_documentation/wiki/Flags#damage)*
```ruby
-- venom_edge weapon source code
powers = {{ id = "extra_poison_damage", name = "Poisoned: +1 damage", cost = 0, tooltip = "Deal +1 damage with melee attack if the target is poisoned." }},
```

<ins>Other Define:</ins>\
* -------------------------------- ATTACK BONUS --------------------------------
* `power_damage_bonus(value, gem_value)` *increases the damage attack-effect*
* `power_range_bonus(value, gem_value)` *increases the range attack-effect*
* `power_pierce(value, gem_value)` *increases the piece attack-effect*
* `power_knockback(value, gem_value)` *increases the knockback attack-effect*
* `power_reach(value, gem_value)` *increases the reach attack*  
-------------------------------- ARMOR BONUS --------------------------------
* `power_speed_bonus(value, gem_value)` *increases the speed of the hero*
* `power_armor_bonus(value, gem_value)` *increases the armor of the hero*
* `power_health_bonus(value, gem_value)` *increases the health of the hero*  
-------------------------------- OTHERS BONUS --------------------------------
* `power_equip_ability(string, number, gem_value)` *add a new effect to use*
* `power_add_uses(string, number, gem_value)` *increases the number of an effect*
* `power_add_uses_per_gem(value)` *ability uses increases per gems spent, automatically set up 3 gem slots. Defaults to 1*
* `power_inflict(flags, gem_value)` *view [Conditions (C)](https://github.com/Willigamer3/druidstone_documentation/wiki/Flags#condition), inflicts a condition on an enemy*
* `power_immunity(flags, gem_value)` *view [Conditions (C)](https://github.com/Willigamer3/druidstone_documentation/wiki/Flags#condition), makes the hero immune to a condition*
* `power_affinity(flags, string, gem_value)` *view [Damage Types (DT)](https://github.com/Willigamer3/druidstone_documentation/wiki/Flags#damage-types), string = `absorb`, `resist`, `weak` or `immune`, changes the resistance of the hero*
* `power_duration_bonus(value, gem_value)` *increases the duration of the effect*
* `power_free_action(gem_value)` *doesn't cost any action points. Defaults to 1*
* `power_name(string, string)` *first string = power effect, second string = name-description-effect*
> [!NOTE]
> "gem_value" can be `nil`
```ruby
-- hunters_bow weapon source code
powers = { power_add_uses("volley", 1, 0), power_equip_ability("aim", 1) },

-- leaf_shirt armor source code
powers = { power_immunity(C_POISON, 0), power_add_uses("shift", 3, 1) },

-- ring accessory source code
powers = { power_health_bonus(2, 0), power_add_uses("shield", 1, 1) },
```

> [!TIP]
> Use `dummy` as the id reference name if you want an ability that can be used an unlimited number of times:
```ruby
-- bandage ability source code
powers = { { id = "dummy", name = "Revive 1 target", cost = 0, tooltip = "%card" } },
```

<ins>Power Function Define:</ins>
* `power_on_kill(id, name, value, function(mob))` *applies a function when an enemy is killed*
* `power_on_damaged(id, name, value, description, function(mob, damage, damage_flags, damage_type, attacker))` *applies a function when an enemy hurts you*
> [!NOTE]
> `power_on_damaged()` is applied after the hit has been taken; if you want your action to happen before the hit, you will need to use `on_damage(mob)` in the mob define object.
```ruby
-- battle_axe weapon source code
powers = {
    power_on_kill("power_attack_on_kill", "Power Attack on kill", 1, function(mob)
    -- without delay_call() power attack gets cleared at the end of attack
    delay_call(function()
        play_sound("power_attack")
        play_flare_effect(mob, "flare2", 5.0)
        set_condition(mob, C_POWER_ATTACK)
    end)
    end,
    "Gain one use of Power Attack when you kill an enemy."),
},

-- chainshirt armor source code
powers = {
    power_on_damaged("barbed", "Barbed", 0, "A creature attacking you from an adjacent square suffers 1 damage.", function(mob, damage, damage_flags, damage_type, attacker)
    local dir = dir_towards2(attacker.x - mob.x, attacker.y - mob.y)
    delay_call(function()
        if obj_distance(mob, attacker) == 1 and attacker.hp > 0 and attacker.map then
            delay(500)
            damage_tile(attacker.map, attacker.x, attacker.y, dir, 1, 0, DT_PHYSICAL, DF_PIERCE_ARMOR)
        end
    end)
end)},
```