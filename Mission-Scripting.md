# Mission Scripting

## Script Setup

The main script is located in the `Survival_Genesis_Blank_script.lua` file, this contains all the major functions and game loops for running the survival mode. The code is laid out so the most critical variables are near the top of the script, this is for easier changes for creators who don't want to change any code.

This is the core section we will be looking at and changing
```
--Easily accessible values to change the Dynamic of the map
local s_BossPerPlayer = false;		--true = bosses spawn per player, false = Only one of each boss will spawn.
local s_SpawnRadius = 5;			--How far can enemies spawn from their marker, keep low to stop outside spawning (5 Default).
local s_BossSpawnRadius = 10;		--How far can Bosses spawn from their marker, keep low to stop outside spawning (10 Default).
local s_WaypointRadius = 5;			--Random position around Waypoints to stop clogging
local s_Assassination = false;		--Does killing the player's ACU cause them to be defeated?
local s_WaveBalance = true;			--If more than 1 category (Land,Air,Navy) is enabled, spawn the reduced ratio of units. If Disabled, spawn 100% of units on table
```

* `s_BossPerPlayer` If set to true, the boss wave table will spawn per player, false will only spawn one.
* `s_SpawnRadius` The radius around the spawn markers that units will spawn randomly, this helps stops units from colliding with each other on spawn.
* `s_BossSpawnRadius` Same as above except for the boss units.
* `s_WaypointRadius` The radius around the marker that units will randomly path to instead of the center, helps stop units clogging.
* `s_Assassination` If true, Same difference as the Assassination gamemode, when a player's ACU dies they are defeated. For survival its recommended to leave this off (false).
* `s_WaveBalance` If true, for each category that is enabled (Land, Air and Navy) the wave table will be balanced accordingly, if false the full table of each category will spawn.

___
## Adding, Removing or Hiding Options
All the survival options can be easily modified in the `Survival_Genesis_Blank_options.lua` file, it is recommended that you only remove options from this file than removing it from the main script.

Each option is separated into their own table with the options file, these can be added to, changed and deleted.

Example:
```
{ 
  default = 1, 
  label = "Survival: Mode", 
  help = "Different survival modes.", 
  key = 'opt_Survival_Gamemode', 
  pref = 'opt_Survival_Gamemode', 
  values = { 
    {text = "Standard",						help = "The classic wave Survival mode", key = 1, },
    {text = "No Point Defense (Unit Survival)",	help = "No point defense turrets, only units can be used to protect your base. Based on Unit Survival (Hard)", key = 2, },
    {text = "Paragon Only",					help = "One paragon to share resources between all Commanders plus resource fabrication (Hard)", key = 3, }, 
    {text = "Reclaim Only",					help = "All mass has to be gathered through reclaim or mass fabrication, Recommended All Factions set to ACUs and the Reclaim Turret Mod (Very Hard)", key = 4, },
    {text = "Experimental Factory",		help = "Only Specially modified Experimental units will spawn. Based on Survival Experimental Factory", key = 5, },
    {text = "RNG Mode",					help = "Totally random units are spawned, including experimentals. Good Luck", key = 6, },
    {text = "Mod units Only",					help = "Only mod units will spawn, requires supported mods to work.", key = 7, },
  }, 
},
```

* `default ` The default sub-option that is selected from the `values` table. The `default` number represents the sub-option selection NOT the key value, doing this incorrectly will cause errors to appear in the lobby chat.
* `label` Title of this option
* `help` Tooltip for this option
* `key` and `pref` The reference to the internal value, referenced in the main script. Better not to touch this.
* `values` The table that holds the sub-option tables

### Removing An Option
Removing an entire option can be done by simply deleting the table of the option, you need to make sure you retain the original curly bracket structure of the file. The format of the file is that all options belong to the parent table `options`, which can be removed but we need to retain the format

Example of the format:
```
options = 
{ --Do not remove this
 { --Beginning of the Option, Start Removal here
   label = "Survival: Mode", 
 } --End of the Option, Stop Removing here
}
```

Example after the option is removed:
```
options = 
{ --Do not remove this
}
```

### Remove Sub-Option
Some options will need to be specific and won't necessarily work with all maps, for this we can remove the sub options quiet easily. Below is the same option as the first option example except with all other gamemodes removed. We simply remove the table of the sub-option we don't want anymore.

Example:
```
{ 
  default = 1, 
  label = "Survival: Mode", 
  help = "Different survival modes.", 
  key = 'opt_Survival_Gamemode', 
  pref = 'opt_Survival_Gamemode', 
  values = { 
    {text = "Standard", help = "The classic wave Survival mode", key = 1, },
  }, 
},
```

### Adding Sub-Option
Similarly to removal of the sub-option we can easily add more options, below we use the build time as an example as the `key` is the actual seconds of build time we are allowing players to choose from.

Example:
```
{ 
  default = 1, 
  label = "Survival: Build Time", 
  help = "Length of initial building time before waves spawn.", 
  key = 'opt_Survival_BuildTime', 
  pref = 'opt_Survival_BuildTime', 
  values = { 
    {text = "0:30", help = "Almost immediate wave start", key = 30, },
  }, 
},
```
Below we duplicate the previous value table and adjust it to our needs, the `text` portion is the text that will appear in the lobby, `help` is the tooltip message when the mouse hovers over the sub option and `key` in this example is the seconds of build time the players will have.
```
{ 
  default = 2, 
  label = "Survival: Build Time", 
  help = "Length of initial building time before waves spawn.", 
  key = 'opt_Survival_BuildTime', 
  pref = 'opt_Survival_BuildTime', 
  values = { 
    {text = "0:30", help = "30 seconds", key = 30, },
    {text = "5:00", help = "5 Mins", key = 300, },
  }, 
},
```
**IMPORTANT**
The `default` value has changed between the two examples, the `default` is the sub-option that this option defaults to. By changing it to `2` we've told the options that we want the 5:00 option to the selected by default.