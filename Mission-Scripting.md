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