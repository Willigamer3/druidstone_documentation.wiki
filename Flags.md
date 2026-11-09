Flags category lists :
* [Level](#level)
* [Object](#object)
* [Mob](#mob)
* [AI](#ai)
* [Item](#item)
* [Target](#target)
* [Even More Target](#even-more-target)
* [Damage](#damage)
* [Damage Types](#damage-types)
* [Astar](#astar)
* [Move](#move)
* [Ignore](#ignore)
* [Say Line](#say-line)
* [Fade](#fade)
* [Music](#music)
* [Color](#color)
* [GUI](#gui)
* [Trigger](#trigger)
* [Spawn](#spawn)
* [Spawner Group](#spawner-group)
* [Condition](#condition)

***
## Level
*Flags for `get_game_flag()` and `set_game_flag()` are:*
| MAP FLAG | DESCRIPTION |
| ------------- | ------------- |
| M_OVERWORLD | ??? |
| M_DARKNESS | Adds the darker ambient atmosphere to the level (doesn't add any fog or darkness plants to the map, doesn't change the music as well). Used often when Cancer appears. If you want to introduce darkness with music and effects during battle, use `apply_darkness_to_map()` instead |
| M_NONCOMBAT_ENCOUNTER | Removes the heroes action panels and end-turn button. You can't attack or hit targets, but you can endless walk and perform actions without any actions and movements points. Use this for your puzzle level |
| M_ALLOW_LEAVING | Displays a button at the top that allows you to leave the level. COMMON ISSUE: you need to enabled 'M_NONCOMBAT_ENCOUNTER' to show the button |
| M_NO_ABORTING | ??? |
| M_DYNAMIC_FOG | Fill the level in full of darkness, leaving the active hero as the only source of light. i.e like Mansion maze level |
| M_DISABLE_ACTION_PANEL | Remove heroes interfaces, their action panels. You can't attack or hit targets, but you can end-turn rounds, walk and perform actions with actions and movements points. |
| M_DISABLE_OBJECTIVES | Hide the Objectives interface |
| M_RESTART_BUTTON | Displays a button at the top that allows you to restart the level (the level and functions are fully reset, only 'GameMode' aren't affected). Use this for your puzzle level. COMMON ISSUE: it causes the editor to lock up by generating a game for you once you’ve clicked the button; You need to leave and restart the game to access to the editor. |
| M_DISABLE_FOG_OF_WAR | ??? |
| M_DEPTH_OF_FIELD | Create a blur effect based on the distance of objects from the camera. As far as is generally known, only the level titlescreen uses this blur effect. COMMON ISSUE: doesn't work properly on editor |
| M_NO_VICTORY | Prevents the victory or defeat text, hero victory animations and the music at the end of the battle and instead create a black fade out. Use this for your interlude/cinematic level |
| M_SLOW_TIME | Slows down the gameplay speed value, including animations, movement and camera zooming. Heroes can no longer move, and creates a special rule message box. Resets at the end of the turn |
| M_NO_AUTOSAVE | Prevents automatic saving at the start of a level/battle |
| M_DISABLE_ALT | Prevents the Alt key from being used to display the additional-level interfaces |
| M_NO_FOG_CLOSE_UP | ??? |
| M_STIRLING_SUMMONED | Used whilst playing the Stirling harmonica, that doesn't summon him, but automatically extract 25% golds at the end of the battle |
| M_REWIND_AVAILABLE | ??? |
| M_AI_PRESERVE_BARRELS | Prevents AIs targets your heroes if they’re close to an explosive barrel (to be honest, I’ve never actually been able to test this properly) |
| M_NO_VICTORY_TEXT | Prevents the victory or defeat text from appearing, but still plays the heroes victory animations and the music |
| M_NO_REEQUIP | Prevents the Re-Equip button from being used when paused |

## Object
*Flags for `clamp_path()`, `find_path()`, `check_los()`, `los_raycast()`, `random_location()`, `random_location_in_room()`, `random_location_near()`, `random_location_within_range()`, `is_blocked()`, `is_move_blocked()`, `is_move_blocked2()`, `aoe_cone_cells()`, `mob_block_flags()`, `clear_flag()`, `get_flag()` and `set_flag()` are:*
| OBJECT FLAG | DESCRIPTION |
| ------------- | ------------- |
| F_ACTIVATED  | Set when an interactive object like "lever" has been activated |
| F_LOCKED | Set for locked doors |
| F_TEMPORARY | Do not persist the object instances in savegames, i.e. effects and such |
| F_FREE_TRANSFORM | Allow object to break free from the grid layout. Blocking flags are ignored for free-transformed objects |
| F_BLOCK_WALKING | Block walking |
| F_BLOCK_FLYING  | Block flying |
| F_BLOCK_MOVE | Block walking and flying |
| F_BLOCK_SIGHT  | Block line of sight |
| F_BLOCK_AI | Block AI controlled creatures |
| F_BLOCK_SUMMON  | Block summoning on the square |
| F_BLOCK_HERO  | Block heroes |
| F_BLOCK_ALL  | All of the block flags above |
| F_BLOCK_CORRUPTION | Makes the AI avoid the square |
| F_IGNORE_HEIGHT  | Ignore heightmap when spawning the object |
| F_SEEN_BY_RAYS | Make mouse rays hit the object. Set this on for objects that you can click. E.g. interactive objects, floors for moving etc |
| F_HIT_BOUNDING_BOX | Make mouse rays hit the bounding instead of the geometry |
| F_INTERACTIVE | Make object interactive |
| F_INTERACT_THROUGH_EDGES  | The object can be interacted with through edge blockers |
| F_INTERACT_ACTION  | Interacting with the object requires an action point (e.g. levers) |
| F_DISABLED | Disable object. Disabled objects are pretty much ignored for all purposes except rendering |
| F_HARD_BLOCKER | Prevent diagonal movement through the square occupied by the object. Does not apply for free-transformed objects |
| F_PLACE_EDGE_BLOCKER | Block the edge of the square occupied by the object. Typically combined with `snap_to = "edge"` |
| F_PLACE_CORNER_BLOCKER  | Block the corner of the square occupied by the object. Typically combined with `snap_to = "vertex"` |
| F_AI_DESTROYABLE| ??? |
| F_HIDE_CLOSEUP | The object is hidden during close-up camera if it is located between the camera and the heroes |
| F_SECRET | The object is a secret, i.e. no tooltips etc. are shown for it |
| F_NO_REDIRECT | Do not redirect to higher priority (i.e. interactive) objects when picking targets with mouse and ray casting |
| F_SPAWNER_EXACT_LOCATION | Spawner only spawns in it's own square. If the square is blocked, nothing is spawned |
| F_SPAWNER_SILENT | Disable default spawn sounds when spawning |
| F_THUMBNAIL_ALWAYS| ??? |
| F_THUMBNAIL_NEVER | ??? |
| F_NO_SILHOUETTE | Do not draw mesh outlines for the object when obstructed / hovered / in tactical mode |
| F_NO_REFLECTION | Optimization: do not render the object when rendering the reflection plane |
| F_BLOCK_HAZARD | The object is hazardous and AI should avoid it if possible. E.g. caltrops |

## Mob
*Flags for `clear_mob_flag()`, `get_mob_flag()`, `set_mob_flag()` and `kill_mob()` are:*
| MOB FLAG | DESCRIPTION |
| ------------- | ------------- |
| MF_IMMUNE_GOLDSMITH_APRON | Mob already attacked a hero with goldsmith's apron so don't drop more gold |
| MF_IMMUNE_OPPORTUNITY_ATTACK | Mob is immune to opportunity attacks |
| MF_IMMOVABLE | Mob is immune to teleporting, pushing, pulling and any other force movement |
| MF_IMMUNE_STEAL | Mob has no money to steal, see use_mug() |
| MF_IMMUNE_MIND_CONTROL | Mob is immune to mind control spell |
| MF_NEUTRAL | Mob belongs to neutral faction, i.e. it attacks nobody and nobody attacks it |
| MF_ALLY | Mob is hero's ally and enemy to other mobs |
| MF_TALK | Displays talk icon over creatures head |
| MF_ALT_TALK | Use alternative talk script |
| MF_OPPORTUNITY_ATTACKED | Mob has already performed an opportunity attack this turn |
| MF_NO_MELEE | Mob with this flag won't do melee attacks |
| MF_FLYING | Mob flies in the air and can cross certain obstacles such as pits. |
| MF_GUEST_STAR | The mob has joined the party as a temporary guest star: can't open inventory, destroyed on death, etc. |
| MF_HIDE_HP | Don't show how many HP the mob has left when hovering over with the mouse |
| MF_REACH | Mob has reach attack |
| MF_UNDEAD | Mob is an undead and can be e.g. bashed |
| MF_LEAVE_CORPSE | Leave corpse on ground, instead of disappering on death (requires die animation) |
| MF_NO_REACHABLE_DILATE | Hack for disabling dilation of reachable squares under cell doors |
| MF_ILLITERATE | Can't use spellbooks |
| MF_EXCLAMATION | Displays an exclamation icon over the mob |
| MF_COUNTERSPELL | Counter offensive spells by casting same spell on original target |
| MF_COUNTER_ATTACK | Counters melee attacks by attacking back |
| MF_ABSORB_MAGIC | For book mimics: damage from spells heal the mob |
| MF_AMPHIBIOUS | Mob can move freely in water |
| MF_STEALTHY | Covers apply for attacks against a stealthy mob |
| MF_NO_LOOT | Do not drop loot when destroyed |
| MF_IMMUNE_CORRUPTION | The mob can pass through corruption tiles suffering damage |
| MF_DAZE_AFTER_SLEEP | When the creatures wakes up from sleep it's dazed for 1 round |
| MF_CANT_INTERACT | For summoned shidos, prevent them from using interactive objects |
| MF_GUARD_ATTACKED | Mob has already performed its guarding attack |
| MF_IMMUNE_BACKSTAB | ??? |

## AI
*Flags for `clear_ai_flag`, `get_ai_flag()`, `set_ai_flag()` and ai_flags from `def_mob(def)` are:*
| AI FLAG | DESCRIPTION |
| ------------- | ------------- |
| AI_DISABLE | Brain is deactivate, can't act, move or attack (can still perform opportunity attack) |
| AI_AGGRESSIVE | Targets the nearest accessible heroes/ally, if there are several targets at the same distance, attack the heroes/ally with the lowest health |
| AI_BULLY | Targets the heroes/ally with the lowest health (it doesn't avoid opportunities) |
| AI_TARGET_MAGES | Targets the nearest accessible heroes/ally, if there are several targets at the same distance, priority target on Oiko |
| AI_AVOID_OPP_ATTACKS | Avoids opportunities to attack, targets the nearest accessible heroes/ally |
| AI_FORCE_ENABLE | ??? |
| AI_IMMOBILE | Cannot moving, but can still perform actions |

## Item
*Used for `found_item_type()`. Mainly for definitions like cards items-abilities and attacks:*
| ITEM FLAG | DESCRIPTION |
| ------------- | ------------- |
| IF_CONSUMABLE | Spend the item from inventory when it is used |
| IF_ACTION | Spend an action point when the item is used |
| IF_END_TURN | Using this item costs all remaining action and movement points |
| IF_FOCUSABLE | ??? |
| IF_SPELL | The ability is a spell (for suffocate, steal spell and dead_magic_zone achievement) |
| IF_OFFENSIVE | Performing this action ends invisibility |
| IF_NO_ALLY_CONFIRM | Do not ask for confirmation when targeting an offensive action to a friendly |
| IF_PRIMARY_ATTACK | Show the damage & range of this item/ability in tooltips |
| IF_HIDDEN | Don't show this item/ability in training, merchant and inventory dialogs |
| IF_TEMPORARY | Temporary items are removed from inventory at the end of mission |
| IF_ARTIFACT | This flag is an artifact ;) |
| IF_UNDOABLE | ??? |
| IF_BASIC_ATTACK | Basic attack ability that can be used when stunned |
| IF_LIGHT_WEAPON | basic weapon tag-flag, all heroes can use light weapon |
| IF_HEAVY_WEAPON | Only Leonhard can use heavy weapons |
| IF_BOW | Only Aava can use bows |
| IF_STAFF | Only Oiko can use staffs |
| IF_SPEAR | Combat training does not apply to spears |
| IF_LEFT_HAND_WEAPON | Attach the weapon to left hand (for bows) |
| IF_TWO_HANDED_WEAPON | Equipping a two-handed weapon needs two weapon slots |
| IF_LIGHT_ARMOR | basic armor tag-flag, all heroes can use light armor |
| IF_HEAVY_ARMOR | Only Leonhard can equip heavy armor |
| IF_MAGE_ARMOR | Only Oiko can equip mage armor |
| IF_NINJA_ARMOR | Only Mochizuki can equip ninja armor |
| IF_CAP_BITS | IF_LIGHT_WEAPON + IF_HEAVY_WEAPON + IF_BOW + IF_STAFF + IF_MAGE_ARMOR + IF_NINJA_ARMOR |

## Target
*Flags for `choose_target()` and `choose_multiple_targets()` are:*
| TARGET FLAG | DESCRIPTION |
| ------------- | ------------- |
| TARGET_MOB | Target square must contain a mob |
| TARGET_THING | Target can be a thing such as a forest willow |
| TARGET_LOS_FROM_MOB | Target must be in line of sight |
| TARGET_LOS_FROM_ORIGIN | There must be a line of sight between target and origin (optional params of choose_target) |
| TARGET_UNBLOCKED | Target square must not contain any blocking objects (regardless of the subject) |
| TARGET_UNBLOCKED_FOR_MOVE | Target square must not contain objects that block the subject from moving to the square either by walking or flying |
| TARGET_UNBLOCKED_FOR_FLYING | Target square must not contain objects that block flying |
| TARGET_UNBLOCKED_FOR_SUMMON | Target square must not contain objects that prevent summoning (e.g. exits) |
| TARGET_IGNORE_MOBS | Ignore mobs for line of fire (TARGET_LOS_FROM_MOB) and blocked (TARGET_UNBLOCKED) checks |
| TARGET_PATH | Requires a walkable path from origin to target |
| TARGET_PATH_IGNORE_ENEMIES | Do not take enemies into account when checking for walkable path from origin to target |
| TARGET_IGNORE_MOVE_COSTS | Shifting, ignore move costs |
| TARGET_MIN_DIST_1 | Requires that target is at least one square away from origin |
| TARGET_MIN_DIST_2 | Requires that target is at least two squares away from origin |
| TARGET_COLOR_MOVE | Use movement color scheme |
| TARGET_KNOCKED_OUT | Allow targeting knocked out heroes |
| TARGET_MELEE | The target cell needs to be targettable by a melee attack |
| TARGET_TRAJECTORY | Draw trajectory line when targetting |
| TARGET_DRAW | Target must be an object that can be targeted with draw |
| TARGET_OPPORTUNITY_ATTACKS | Visualize opportunity attacks, works only with TARGET_PATH |
| TARGET_SELF | Allow targetting self |
| TARGET_NO_DIALOG | Don't show the dialog with item description |
| TARGET_NO_STACKING | Don't allow targetting squares with map markers |
| TARGET_MOVABLE | The target must be movable, ie. must not have MF_IMMOVABLE |
| TARGET_AOE_IGNORE_ALLIES | Don't target allies with aoe |
| TARGET_SEPARATE | For choose_multiple_targets(), don't allow targeting the same mob more than once |
| TARGET_PULL | Show pull visualization |
| TARGET_NO_CACHING | Don't cache affected cells but call iterator each frame |
| TARGET_IGNORE_LAST_MOVE_COST | Ignore move cost for the last step of the path |
| TARGET_IGNORE_PHASED_OUT | Allow targeting phased out mobs |
| TARGET_ALWAYS_DRAW_AOE | Always draw affected area if when the target is invalid (for chain lightning) |

## Even More Target
*Set through option.flags2 parameter of `choose_target()` and `choose_multiple_targets()`:*
| TARGET FLAG 2 | DESCRIPTION |
| ------------- | ------------- |
| TARGET2_NO_MULTIPLE_MARKERS | Don't add markers in squares that already have markers |
| TARGET2_DONT_PLACE_MARKER | Don't add map marker to selected square |
| TARGET2_DISABLE_BUTTON | Disable "Attack" button in the use item dialog |

## Damage
*Flags for `knockback_mob()`, `knockback_mobs()`, `damage_tile()`, `explosion()`, `make_attack_params()` and `set_damage_flags()` are:*
| DAMAGE FLAG | DESCRIPTION |
| ------------- | ------------- |
| DF_CRITICAL | Not in use |
| DF_DELAY_DEATH | Don't kill mobs immediately, instead add killed mobs into queue for mass kill effects |
| DF_TIMESTAMP | Check mob timestamp (filters duplicates when AoEs target large mobs) |
| DF_NO_LOOT | No loot given if the target dies (e.g. AI destroys forest willows) |
| DF_NO_DAMAGE_SOUND | Don't play an object specific sound when hit |
| DF_NO_HIT_ANIM | Do not play hit anims for the target |
| DF_NO_DIE_ANIM | Do not play die anims for the target |
| DF_NO_DAMAGE_TEXT | Do not show damage text |
| DF_NO_HIT_EFFECT | Do not show hit particles |
| DF_NO_DEATH_EFFECT | Do not show death particles |
| DF_RANGED | Attack type 'ranged' (bow, throwing knives, etc.), attack type is 'melee' if DF_RANGED or DF_MAGIC is not set |
| DF_MAGIC | Attack type 'magic' (fire, ice, etc.) |
| DF_PIERCE_ARMOR | Damage pierces through armor and protect spell (but not full protect!) |
| DF_INFLICT_ALWAYS | Inflict condition even if the attack did not deal any damage (for centipede poison attack) |
| DF_NO_DELAY_MELEE | Don't delay in melee_attack() |
| DF_KNOCKBACK | Knockback the target after hit |
| DF_LAVA | Damage comes from falling into lava pit |
| DF_NO_SPAWN_ON_DEATH | Do not spawn corpses etc. |
| DF_SWEEP | Attack mobs on the left and right side of the target |
| DF_EXTRA_POISON_DAMAGE | Target suffers 1 extra damage if it's poisoned (for venom edge) |

## Damage Types
*Used for `mob_affinity()`, `damage_tile()`, `make_attack_params()`. Also for definition like cards, abilities, attacks:*
| DAMAGE TYPE | DESCRIPTION |
| ------------- | ------------- |
| DT_PHYSICAL | ??? |
| DT_FIRE | ??? |
| DT_LIGHTNING | ??? |
| DT_COLD | ??? |
| DT_ACID | ??? |
| DT_WATER | ??? |
| DT_CURE| ??? |

## Astar
*Flags for `find_path()`, `find_path_for_mob()` and `ai_move_to_cautious()` are:*
| ASTAR FLAG | DESCRIPTION |
| ------------- | ------------- |
| ASTAR_ADJACENT | Find path to adjacent cell of target |
| ASTAR_PARTIAL | Return partial (shortest) path if path to target could not be found |
| ASTAR_DISTANCE | Return only the distance to target instead of path. This is a bit dangerous, as it returns the number of steps instead of the number of moves the path takes |
| ASTAR_IGNORE_TARGET | Ignore blocked status of target cell |
| ASTAR_IGNORE_ALLIES| Find paths through allies |
| ASTAR_IGNORE_ENEMIES | Find paths through enemies |
| ASTAR_IGNORE_NEUTRALS | Find paths through netrals |
| ASTAR_IGNORE_AI_DESTROYABLES | Find paths through destroyable objects (with a higher cost, though) |
| ASTAR_IGNORE_MOVE_COSTS | Ignore terrain move costs |
| ASTAR_IGNORE_INTERACT_THROUGH_EDGES | This is used by find_path_for_hero - choose target should never (?) allow going through edges |
| ASTAR_IGNORE_MOBS | ASTAR_IGNORE_ALLIES & ASTAR_IGNORE_ENEMIES flags require a mob to be passed in to find_path(), this one works without a mob |
| ASTAR_IGNORE_THINGS | ??? |
| ASTAR_IGNORE_HAZARDS | ??? |
| ASTAR_BLOCK_UNEXPLORED | Treat squares that do not have CF_KNOWN flag set as blockers |
| ASTAR_REVERSE | Return the path reversed |
| ASTAR_AVOID_OPPORTUNITY_ATTACKS | ??? |
| ASTAR_IGNORE_LAST_MOVE_COST | ??? |
| ASTAR_AVOID_DANGER | Avoid cells marker with CF_DANGER |

## Move
*Flags for `push_mob()` and `update_mob_movement()` are:*
| MOVE FLAG | DESCRIPTION |
| ------------- | ------------- |
| MOVE_IGNORE_BLOCKING | Ignores all blocking when moving |
| MOVE_STARTING | Move is just starting; use start animations if available |
| MOVE_ENDING | Move is ending; do not allow overshooting and make it possible to detect whether mob is still going to move |
| MOVE_SILENT | ??? |
| MOVE_NO_OPPORTUNITY_ATTACKS | Do not provoke opportunity attacks when moving |
| MOVE_NO_GUARDING | Do not provoke guarding when moving |
| MOVE_SLIDE | Don't play movement animations, just slide the mob to place (for knockback etc.) |
| MOVE_WALK | Don't run, walk |
| MOVE_KNOCKBACK | Knockbacking ignores pits, etc. |
| MOVE_IGNORE_HAZARDS | Do not let hazards such as caltrops block the movement |

## Ignore
*Flags for `is_move_blocked()` and `is_move_blocked2()` are:*
| IGNORE FLAG | DESCRIPTION |
| ------------- | ------------- |
| IGNORE_MOBS_GOOD | Ignore the mobs on the heroes' side |
| IGNORE_MOBS_EVIL | Ignore the mobs on the enemies' side |
| IGNORE_MOBS_NEUTRAL | Ignore neutral mobs |
| IGNORE_THINGS | Ignore things, e.g. chests, exploding barrels, crates etc. |
| IGNORE_MOVE_COSTS | Ignore costs of moving |
| IGNORE_MOBS | Ignore mobs |

## Say Line
*Flags for `say_line()` and `say_line_async()` are:*
| SAY_LINE FLAG | DESCRIPTION |
| ------------- | ------------- |
| SAY_LINE_NO_ARROW | Do not draw an arrow below or above the dialog |
| SAY_LINE_NO_NAME | Do not draw the hero's name |
| SAY_LINE_FLIP_X | Flip the dialog box horizontally |
| SAY_LINE_FLIP_Y | Flip the dialog box vertically |
| SAY_LINE_IMMEDIATE | Say the whole text immediately |
| SAY_LINE_SAMPLE_HEAD | Samples head position on first frame and keeps the bubble there |
| SAY_LINE_DISABLE_OPT1 | Disable dialogue option 1 |
| SAY_LINE_DISABLE_OPT2 | Disable dialogue option 2 |
| SAY_LINE_DISABLE_OPT3 | Disable dialogue option 3 |
| SAY_LINE_DISABLE_OPT4 | Disable dialogue option 4 |
| SAY_LINE_NO_FOCUS | Don't focus camera |

## Fade
> [!WARNING]
> This flag is incomplete due to lack of documentation, several Fade flags are potentially missing.

*Flags for `fade()` and `fade_async()` are:*
| FADE FLAG | DESCRIPTION |
| ------------- | ------------- |
| FADE_IN | ??? |
| FADE_OUT | ??? |
| FADE_GUI | ??? |
| FADE_AUDIO | ??? |
| FADE_BLACK | ??? |

## Music
> [!WARNING]
> This flag is incomplete due to lack of documentation, several Music flags are potentially missing.

*Flags for `play_music()` and `resume_music()` are:*
| MUSIC FLAG | DESCRIPTION |
| ------------- | ------------- |
| MUSIC_FADE_IN | ??? |
| MUSIC_FADE_OUT | ??? |
| MUSIC_PLAY_ONCE | ??? |
| MUSIC_CROSSFADE | ??? |
| PLAY_ONCE_PER_FRAME | ??? |

## Color
*You can use colour codes instead of hexadecimal values, but use a hexadecimal value if you want more specific colours. Flags for `say_line()`, `say_line_async()` and all the ctx hooks and GUI like `confirm_use_item()`, `add_damage_text()`, `add_damage_text2()`, `image_button()`, `slider()`, `text_button()`, `fade()`, `fade_async()` and `reset_fade()`:*
| COLOR FLAG | DESCRIPTION |
| ------------- | ------------- |
| COLOR_WHITE | ??? |
| COLOR_BLACK | ??? |
| COLOR_RED | ??? |
| COLOR_BLUE | ??? |
| COLOR_DARK_BLUE | ??? |
| COLOR_YELLOW | ??? |
| COLOR_GREEN | ??? |
| COLOR_DARK_GREEN | ??? |
| COLOR_ORANGE | ??? |
| COLOR_BROWN | ??? |
| COLOR_PINK | ??? |
| COLOR_PURPLE | ??? |
| COLOR_TEXT_ACTION | ??? |

## GUI
> [!WARNING]
> This flag is incomplete due to lack of documentation, several GUI flags are potentially missing.

*Flags for `add_damage_text()` and `add_damage_text2()` are:*
| GUI FLAG | DESCRIPTION |
| ------------- | ------------- |
| GUI_CENTER | ??? |
| DMG_TEXT_COUNTDOWN | ??? |

## Trigger
*Used for definition object with trigger_flags:*
| TRIGGER FLAG | DESCRIPTION |
| ------------- | ------------- |
| TRIGGER_WALKING | Trigger the object when a mob walks on it |
| TRIGGER_FLYING | Trigger the object when a mob flies on it |
| TRIGGER_DEAD | Trigger the object even when the mob is dead |

## Spawn
*Flags for `spawn()` are:*
| SPAWN FLAG | DESCRIPTION |
| ------------- | ------------- |
| SPAWN_DONT_TRIGGER_ON_SPAWN | Don't trigger on_spawn callback when spawning the object |
| SPAWN_DONT_SAMPLE_HEIGHT | Don't sample heightmap when determining the world space position for the object |
| SPAWN_ATTACHMENT | For weapons etc., don't generate id & add object to map |
| SPAWN_SILENT | Do not play spawn_sound when spawning |

## Spawner Group
*Flags for `activate_spawner_group()` are:*
| SPAWNER FLAG | DESCRIPTION |
| ------------- | ------------- |
| SPAWNER_FOCUS_CAMERA | The camera is focused to each spawner in the spawn group |
| SPAWNER_DESTROY_SELF | The spawner self-destructs after spawning |
| SPAWNER_NO_DELAY | Don't delay after spawning |
| SPAWNER_NO_EFFECTS | Don't use spawn effects |
| SPAWNER_NO_WAIT_SPAWNFX | Don't block for the duration of the spawn FX |

## Condition
*Used for `clear_condition()`, `get_condition()`, `get_condition_value()`, `has_any_condition()`, `is_harmful_condition()`, `set_condition()`, `condition_description()`. Also for definition like weapons, abilities, attacks:*
| CONDITION ID | IMMUNITY ID | DESCRIPTION  |
| ------------- | ------------- | ------------- |
| C_POISON | IMMUNE_POISON | Incoming damage is increased by 1. End when recovers health (duration has no effect) |
| C_INVISIBILITY | IMMUNE_INVISIBILITY | Cannot be targeted by ennemies and does not perform opportunity attacks. End in X round or when the creature performs an offensive action |
| C_FREEZE | IMMUNE_FREEZE | Cannot move or take action. End in X round |
| C_BURN | IMMUNE_BURN | Suffer 1 fire damage at the start of each round. End in X round (2 round by default) |
| C_CHARGED | IMMUNE_CHARGED | Gains an extra action point at the start of each round. End in X round (1 round by default) |
| C_PROTECT | IMMUNE_PROTECT | +2 bonus to armor. End in X round (1 round by default) |
| C_PROTECT_FULL | IMMUNE_PROTECT_FULL | All damage taken is reduced to zero End in X round |
| C_SLEEP | IMMUNE_SLEEP | Cannot take any action. End in X round or when damaged (1 round by default) |
| C_FOCUS | IMMUNE_FOCUS | The next spell cast is more potent (duration has no effect ; Can be used one time) |
| C_CONFUSED | IMMUNE_CONFUSED | Cannot be controlled and take random actions on its turn. End in X round (2 round by default) |
| C_SLOWED | IMMUNE_SLOWED | Movement speed is reduced to 2. End in X round (1 round by default) |
| C_RALLIED | IMMUNE_RALLIED | Used for dark_knight mob ; +1 bonus to damage. Ends when the last Dark Knight is killed (duration has no effect) |
| C_GUARDING  | IMMUNE_GUARDING | +1 bonus to armor and automatically performs a melee attack against the first enemy moving to an adjacent square (duration has no effect ; works only when the mob end his turn) |
| C_DODGING | IMMUNE_DODGING | Next attack against the creature misses |
| C_BLEEDING | IMMUNE_BLEEDING | Suffer 1 damage at the start of each round (Not affected by armor). End in X round (1 round by default) |
| C_STUNNED | IMMUNE_STUNNED | Cannot use abilities. End in X round |
| C_ENRAGED | IMMUNE_ENRAGED | Used for eoten mob ; Gains Speed +2 and an extra action point each round. End in X round (2 round by default) |
| C_PHASED_OUT | IMMUNE_PHASED_OUT | Used for stalker mob ; Can only be targeted and damaged with melee attacks from an adjacent square. Ends when damaged  |
| C_GRADUAL_PETRIFY | X | Gradually turning into stone. The creature is completely petrified in X round (automatically petrified if duration isn't defined) |
| C_PETRIFIED | IMMUNE_PETRIFY | Cannot act. The creature is destroyed if it receives any damage |
| C_STRENGTHENED | IMMUNE_STRENGTHENED | +1 bonus to damage. End in X round (2 round by default) |
| C_STOPPED | IMMUNE_STOPPED | Cannot move, attack or react in any way. End in X round (1 round by default) |
| C_DAZED | IMMUNE_DAZED | 50% chance to miss with attacks and can not perform opportunity attacks. End in X round |
| C_WEAKENED | IMMUNE_WEAKENED | -1 penalty to damage. Lasts until the end of the battle (duration has no effect) |
| C_POSSESSED | IMMUNE_POSSESSED | Controlled by its possessor. End in X round (2 round by default) |
| C_SHIELDED | IMMUNE_SHIELDED | Block next X sources of damage (2 sources by default) |
| C_REGENERATE | IMMUNE_REGENERATE | Recovers 1 health at the start of each round. Lasts until the end of battle |
| C_DISEASED | IMMUNE_DISEASED | Cannot recover health by any means. End in X round (2 round by default) |
| C_POWER_ATTACK | IMMUNE_POWER_ATTACK | +1 bonus to damage with next melee or ranged attack (duration has no effect) |
| C_CHARMED | IMMUNE_CHARMED | Used for siren mob ; Can't attack its charmer or any of its kind. End when damaged (duration has no effect) |
| C_COMMANDED | IMMUNE_COMMANDED | Used for skeleton_boss mob ; Receives +2 bonus to health. Ends when the last Skeleton Boss is killed |
| C_SUFFOCATING | IMMUNE_SUFFOCATING | Used for siren mob ; Cannot cast spells and receives 1 damage at the start of each round. End in X round (1 round by default) |
| C_DEFENDED | IMMUNE_DEFENDED | leonhard passive ; Receives +1 armor bonus from an adjacent ally with the Defender ability |
| C_GUARDED | IMMUNE_GUARDED | Receives +1 armor bonus from an adjacent guarding ally |
| C_IMMOBILIZED | IMMUNE_IMMOBILIZED | Movement speed is reduced to 0. End in X round |
| C_DEFENDING | IMMUNE_DEFENDING | Used for sorceress_true_form ; Retaliates when attacked (duration has no effect ; It's seems doesn't work?) |
| C_OILED | IMMUNE_OILED | Suffer 2 extra damage from fire. Ends when damaged by fire (duration has no effect) |
| C_LEECH_FOREST | IMMUNE_LEECH_FOREST | Used for sorceress_true_form ; Recovers 5-8-10 healths at the start of enemy turn |
| X | IMMUNE_ALL | The mob is immune to all conditions (used for mob like wasp_nest for example) |