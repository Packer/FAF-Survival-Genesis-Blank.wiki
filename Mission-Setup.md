# Editing the Scripts
If you're new to script editing, you only need a simple text editor such as Notepad on windows, simply open the lua files with notepad and basic edits should be possible.
For more information on Mission Scripting, check out this FAForever wiki page ([Link](https://wiki.faforever.com/en/Mission-Scripting))

# Scenario File Setup
The scenario file is almost exactly the same as a standard generated scenario file, except for one line. The directory line is a necessary line that saves a lot of overhead each map version but can be easily deleted by Map Editors, its important to keep a backup on hand or be aware that this line is easily deleted.
It is recommended that you keep a copy of the map's scenario file open in a notepad while you work in a map editor and save the notepad after every map editor save.

Example:
`directory = '/maps/survival_genesis_blank.v0001/',`

Example of Scenario file with the directory line:
```
version = 3 -- Lua Version. Dont touch this
ScenarioInfo = {
    name = "Survival Genesis Blank",
    description = "Survival mode created by Packer.",
    preview = '',
    map_version = 1,
    type = 'skirmish',
    starts = true,
    size = {512, 512},
    reclaim = {0, 0},
    map = '/maps/survival_genesis_blank.v0001/survival_genesis_blank.scmap',
    save = '/maps/survival_genesis_blank.v0001/survival_genesis_blank_save.lua',
    script = '/maps/survival_genesis_blank.v0001/survival_genesis_blank_script.lua',
    directory = '/maps/survival_genesis_blank.v0001/',
    norushradius = 40,
    Configurations = {
        ['standard'] = {
            teams = {
                {
                    name = 'FFA',
                    armies = {'ARMY_1', 'ARMY_2', 'ARMY_3', 'ARMY_4', 'ARMY_5', 'ARMY_6'}
                },
            },
            customprops = {
                ['ExtraArmies'] = STRING( 'ARMY_17 NEUTRAL_CIVILIAN ARMY_SURVIVAL_ALLY ARMY_SURVIVAL_ENEMY' ),
            },
        },
    },
}
```


# Markers
The pathing of the survival AI is relatively simplistic and uses its own navigation system through the maps markers. It follows a simple but powerful naming rule set to allow per player lanes or scattered spawning and expanded pathing.

### Required Markers 
The bare minimum amount of markers required for a **1 player** game, they should be in all capitals:
```
ARMY_1
DEFENSE_SPAWN
LAND_SPAWN_1
AIR_SPAWN_1
NAVY_SPAWN_1
LAND_PATH_1_1
AIR_PATH_1_1
NAVY_PATH_1_1
NUKE1
BASE1
LANDBOSS_SPAWN_1
AIRBOSS_SPAWN_1
NAVYBOSS_SPAWN_1
LANDBOSS_PATH_1_1
AIRBOSS_PATH_1_1
NAVYBOSS_PATH_1_1
```

## Marker Name Conventions
The system is broken down into a simple Spawn, Waypoints and Objective Target path. Each spawn is representative of a corresponding _ARMY_, if the "Lane Spawn" option is set to "Player Lanes", only the corresponding filled _ARMY_ number slots will spawn enemies, otherwise "All Lanes" will cause enemies to be spawned at all of the same type _SPAWN_ markers.

A Basic _LAND_ marker setup for `ARMY_1`
```
LAND_SPAWN_1
LAND_PATH_1_1
LAND_PATH_1_2
```
The first number represents the _ARMY_ number or "Lane", the 2nd number represents the position along the waypoints. In the above example, a unit will spawn at `LAND_SPAWN_1` move to ` LAND_PATH_1_1` then continue to `LAND_PATH_1_2` and so on, after it finishes all available waypoints it will then move to the `DEFENSE_SPAWN` structure.

This works exactly the same with all other markers, example of the _AIR_ and _NAVY_:
```
AIR_SPAWN_1
AIR_PATH_1_1
AIR_PATH_1_2

NAVY_SPAWN_1
NAVY_PATH_1_1
NAVY_PATH_1_2
```
Boss spawn and pathways are also follow this convention:
```
LANDBOSS_SPAWN_1
LANDBOSS_PATH_1_1
LANDBOSS_PATH_1_2
```

## Marker Descriptions

* `ARMY_#` -
The player's spawn marker, the mass and hydro resources will spawn offset from this marker. Example `ARMY_1`

* `DEFENSE_SPAWN` -
The marker position the Defense Structure will spawn, recommended to keep this behind the players.

 * `LAND_SPAWN_#` `AIR_SPAWN_#` `NAVY_SPAWN_#` `LANDBOSS_SPAWN_#` `AIRBOSS_SPAWN_#` `NAVYBOSS_SPAWN_#` -
This is the spawn positions of the enemy units, each spawn # should reflect the closest or targeted player.
Example:
`LAND_SPAWN_1`

* `LAND_PATH_#_##` `AIR_PATH_#_##` `NAVY_PATH_#_##` `LANDBOSS_PATH_#_##` `AIRBOSS_PATH_#_##` `NAVYBOSS_PATH_#_##` -
The waypoints, # is the ARMY lane it represents, ## is the numbered position of the waypoint starting from 1.
Example:
`LAND_PATH_1_1`

* `NUKE#`-
The spawn position of Strategic Missile Launchers, they should be placed out of the way of units path.
Example:
`NUKE1`


### 4 Player Game Marker Example
Minimum Required Markers for a 4 player game:
```
ARMY_1
ARMY_2
ARMY_3
ARMY_4
DEFENSE_SPAWN
LAND_SPAWN_1
LAND_SPAWN_2
LAND_SPAWN_3
LAND_SPAWN_4
AIR_SPAWN_1
AIR_SPAWN_2
AIR_SPAWN_3
AIR_SPAWN_4
NAVY_SPAWN_1
NAVY_SPAWN_2
NAVY_SPAWN_3
NAVY_SPAWN_4
LAND_PATH_1_1
LAND_PATH_2_1
LAND_PATH_3_1
LAND_PATH_4_1
AIR_PATH_1_1
AIR_PATH_2_1
AIR_PATH_3_1
AIR_PATH_4_1
NAVY_PATH_1_1
NAVY_PATH_2_1
NAVY_PATH_3_1
NAVY_PATH_4_1
NUKE1
LANDBOSS_SPAWN_1
AIRBOSS_SPAWN_1
NAVYBOSS_SPAWN_1
LANDBOSS_PATH_1_1
AIRBOSS_PATH_1_1
NAVYBOSS_PATH_1_1
```
