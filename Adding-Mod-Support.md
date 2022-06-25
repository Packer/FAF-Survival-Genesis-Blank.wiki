# Adding Mod Support
Additional mod support required only minor changes to the main script and an additional unit table lua file. Much like the Wave Table, a Unit Table is where the Wave tables reference each unit category and randomly selects units from. Each mod's and core game table gets combined into a single Unit Table when the match starts, allowing for mod support.

## Creating a New Mod Unit table
The Survival Genesis Blank comes with an empty Unit table ready for populating, `Units_Blank.lua` located in the `Units` folder. Make a copy of this and rename it to an easily identifiable name that matches the mod you're adding support for. For example, a mod called *Mega Robots* can have something named like: `Units_MegaRobots.lua`. The table inside will look similar to this, blank and ready for populating:

```
local s_UnitTable = 
{
	["Land T1"] = 
	{
		--1 Scout
		{
		},
		--2 Assault
		{
		},
		--3 Support
		{
		},
		--4 Ranged
		{
		},
		--5 Custom	
		{
		},
		--6 Experimental	
		{
		},
	},
}
```
Each table is broken down into `Type` and `Tech Level`, above is the T1 Land units that will be randomly selected from each `category` in the Wave Table. Each `Category` allows us to control the balance of the spawning similar units from the base game and mods without having to specify each unit blueprint in the Wave Table, giving us mod support.

Now we need to add the mod to our main script so it'll be loaded in. Inside `Survival_Genesis_Blank_script.lua`, look for the `s_Mods` table. Below is an example of what the s_Mod table will look like, the 1st position is a bool to check if this mod is loaded (Done internally), 2nd is the Mod's exact name, 3rd is the name of our mod table for this mod.
```
-- Mod Support
local s_Mods = 
{
	{true,  "Base", 'Units_Base.lua'},	   --1
	{false, "Nomads", 'Units_Nomads.lua'},     --2
	{false, "BrewLAN", 'Units_BrewLAN.lua'},   --3
        ...
}
```
At the bottom of the table, add a new line that matches the above but with the new mod. 

**IMPORTANT:** The 1st string name needs to match the mod's internal name EXACTLY. To find this internal name, navigate to the mod's folder, open it's `mod_info.lua` and `name = "Mod Title"` is what you're looking for. You want the name minus the quotes.

Following the same example before, this is how we add MegaRobots:

```
-- Mod Support
local s_Mods = 
{
	{true,  "Base", 'Units_Base.lua'},	   --1
	{false, "Nomads", 'Units_Nomads.lua'},     --2
	{false, "BrewLAN", 'Units_BrewLAN.lua'},   --3
	{false, "Mega Robots", 'Units_MegaRobots.lua'},   --4
}
```
The script should load now when that mod is active. However we still need to populate the unit table.
## Populating Unit Table
Similarly to the Wave Table, we will be populating the Unit Table with Blueprint names. There are several ways to populate the Unit Table, the easiest way is to open a Single Player Skirmish with Cheats enabled and the mod enabled (Recommend infinite pauses). When in game press Alt + F2 to open the cheat menu, it should look like this:
![image](https://user-images.githubusercontent.com/4197534/175783012-eac98eb0-1cae-4e6d-9ad5-ee2e0c27b142.png)

As shown above, I have selected the `Hyper Exp Ti` as a source, this will only show units (Blueprints) from that mod. We can then select the `Type` and `Tech Level`. Select the Type as Land and Tech level to Tech 1. This will now show the T1 Land units which will give us thier Blueprint ID's on the left of their name. **Note**, if the field below is blank, this mod does not have units for this Type and Tech. Move onto the next `Type` or `Tech Level`.

Back in our Unit Table we can add our first unit. Sorting by `Type` and `Tech Level` allows us to easily focus on populating our specific table. For this example I will populate a Land T1 with the base game's units.

```
	["Land T1"] = 
	{
		--1 Scout
		{
			'UEL0101', 'URL0101', 'UAL0101', 'XSL0101',	--Scouts
		},
		--2 Assault
		{
			'UEL0106','URL0106','UAL0106',				--Light Bots
			'UEL0201','URL0107','UAL0201','XSL0201',	--Tanks
		},
		--3 Support
		{
			'UEL0104','URL0104','UAL0104','XSL0104',	--AA
		},
		--4 Ranged
		{
			'UEL0103','URL0103','UAL0103','XSL0103',	--Artillery
		},
		--Mod Custom Units -- That dont fit in the other categories
		--5 Custom
		{
		
		},
		--Mod Exp Units that are above all other
		--6 Experimental
		{
		
		}
	},
```

## Balancing
Balancing will depend on the experience you want to create as well as understanding how these units will spawn. General balancing rules example below that all currently supported mods follow will be shown. Each `Category` are mostly self explanatory but some details and reasoning below will help better understand. Below each `Type` shares `categories`, this is intentional as they follow the same or similar rules.

### Land
* Scout - Unit's that specifically are Intel gathering, such as the Land Scout or a Mobile Radar.
* Assault - Any Medium range damage dealing unit, Tanks, Bots etc.
* Support - Stealth, Cloak, Anti-Air, Shield, Tactical Missile Defense. Any type of unit that supports other units.
* Ranged - Artillery, Mobile Missile Platforms. Unit's with large ranges.
* Custom - Unit's that are usually powerful but Unique enough not to be in any other category, rarely spawned.
* Experimental - Not to be confused with Tech 4 units, these are SUPER units for their tier, rarely spawned.

### Air
* Spy - Any Intel dedicated aircraft.
* Fighter - Air to Air combat units
* Support - Special support units that provide shields, stealth or any low spawn rate units such as self destructing units.
* Ranged - Usually modded units that have much larger range than regular air units.
* Custom - Special air units that don't fit into any other categories, rarely spawned.
* Experimental - Super Air units in each of their tiers, often used as Boss level units. Rarely spawned.
* Bomber - Any units that bomb ground units.
* Gunship - Any gunship/Hovering units that generally hover in place than fly around.

### Navy
* Submarine - Any submersible navy units,
* Assault - Battleships, any combat focused navy unit.
* Support - Any Non-combat navy units, such as Shield Boats or Aircraft Carriers
* Ranged - Long Ranged ships that will generally sit very far away when attacking
* Custom - Unique ships that don't fit in other categories, rarely spawned.
* Experimental - Super units that are very power in their tier, rarely spawned.
