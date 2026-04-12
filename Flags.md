Flags category lists :
* [Level](#level)
* [Object](#object)
* [Mob](#mob)
* [AI](#ai)
* [Item](#item)
* [Target](#target)
* [Even More Target](#even-more-target)

***
## Level
| MAP FLAG | DESCRIPTION |
| ------------- | ------------- |
| M_OVERWORLD | ??? |
| M_DARKNESS | ??? |
| M_NONCOMBAT_ENCOUNTER | ??? |
| M_ALLOW_LEAVING | ??? |
| M_NO_ABORTING | ??? |
| M_DYNAMIC_FOG | ??? |
| M_DISABLE_ACTION_PANEL | ??? |
| M_DISABLE_OBJECTIVES | ??? |
| M_RESTART_BUTTON | ??? |
| M_DISABLE_FOG_OF_WAR | ??? |
| M_DEPTH_OF_FIELD | ??? |
| M_NO_VICTORY | ??? |
| M_SLOW_TIME | ??? |
| M_NO_AUTOSAVE | ??? |
| M_DISABLE_ALT | ??? |
| M_NO_FOG_CLOSE_UP | ??? |
| M_STIRLING_SOMMONED | ??? |
| M_REWIND_AVAILABLE | ??? |
| M_AI_PRESERVE_BARRELS | ??? |
| M_NO_VICTORY_TEXT | ??? |
| M_NO_REEQUIP | ??? |

## Object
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
| F_PLACE_EDGE_BLOCKER | Block the edge of the square occupied by the object. Typically combined with snap_to = "edge" |
| F_PLACE_CORNER_BLOCKER  | Block the corner of the square occupied by the object. Typically combined with snap_to = "vertex" |
| F_HIDE_CLOSEUP | The object is hidden during close-up camera if it is located between the camera and the heroes |
| F_SECRET | The object is a secret, i.e. no tooltips etc. are shown for it |
| F_NO_REDIRECT | Do not redirect to higher priority (i.e. interactive) objects when picking targets with mouse and ray casting |
| F_SPAWNER_EXACT_LOCATION | Spawner only spawns in it's own square. If the square is blocked, nothing is spawned |
| F_SPAWNER_SILENT | Disable default spawn sounds when spawning |
| F_NO_SILHOUETTE | Do not draw mesh outlines for the object when obstructed / hovered / in tactical mode |
| F_NO_REFLECTION | Optimization: do not render the object when rendering the reflection plane |
| F_BLOCK_HAZARD | The object is hazardous and AI should avoid it if possible. E.g. caltrops |

## Mob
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
| AI FLAG | DESCRIPTION |
| ------------- | ------------- |
| AI_DISABLE | ??? |
| AI_AGRESSIVE | ??? |
| AI_BULLY | ??? |
| AI_TARGET_MAGES | ??? |
| AI_AVOID_OPP_ATTACKS | ??? |
| AI_FORCE_ENABLE | ??? |
| AI_IMMOBILE | ??? |

## Item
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
*Set through option.flags2 parameter of choose_target and choose_multiple_targets.*
| TARGET FLAG 2 | DESCRIPTION |
| ------------- | ------------- |
| TARGET2_NO_MULTIPLE_MARKERS | Don't add markers in squares that already have markers |
| TARGET2_DONT_PLACE_MARKER | Don't add map marker to selected square |
| TARGET2_DISABLE_BUTTON | Disable "Attack" button in the use item dialog |
