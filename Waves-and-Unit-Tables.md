# Waves and Unit Tables
Wave and Unit tables allow us to dictate what kinds of units we want to spawn per wave in our maps. The way the script is setup is that Unit Tables define what exact unit blueprint belongs in each tier/tech and category, while the Wave table references those Unit table collections and randomly selects from those sub tables to add variety. The script is setup in this way to allow for things like Mod support, in which mod unit tables are categorized in the same way allowing these tables to be merged in the units to seamlessly integrate. We still retain most control by being able to define what units belong in what category or simply remove the unit from the table all together.

The end goal being that we can have as many or as little mods activated and the maps balance will change accordingly to the mod units added.

# Waves
Waves of units can be spawned over the set Wave Frequency or all at once at the start of the wave, defined by the host of the lobby (See [Options](https://github.com/Packer/FAF-Survival-Genesis-Blank/wiki/Mission-Scripting#adding-removing-or-hiding-options))

The math of how a wave is calculated:
`(Unit count / Wave Frequency) * wave multiplier` Rounded up.
For example if I had 60 Units and 60 second Wave Frequency with a x2 Wave Multiplier, it would spawn 2 units a second. It is worth noting that the spawning thread updates once a second which triggers the spawning.

## Creating a Wave Table
The wave table is made up of categories tables which define the type of unit (Land / Air / Navy) or functionality. Unit categories have sub categories which defines the amount of units to spawn from it over the wave. 

### All wave table categories:
```
Land T1
Land T2
Land T3
Land T4
Air T1
Air T2
Air T3
Air T4
Navy T1
Navy T2
Navy T3
Navy T4
Title
Nuke
Base
Custom
Boss
```
* `Land T#` - Land units
* `Air T#` - Air Units
* `Navy T#` - Navy units
* `Title` - Text that shows at the start of the wave
* `Nuke` - Spawning of nuke Launchers and firing nuke volleys
* `Base` - Spawning of enemy structures that can be killed for victory
* `Custom` - Spawning specific units
* `Boss` - Special boss unit with modifiers

Each wave can only include one of each category.

Example of a wave table with only a single wave.
```
local s_Waves = 
{
	{	--Wave 1
		["Title"] = "Wave 1 - Example of a basic wave",
		["Land T1"] =
		{
			1,	--Scout 
			1,	--Assault 
			1,	--Support
			1,	--Ranged
			1,	--Custom
			1,	--Experimental
		},
	},
}

```

# Unit Table / Mod Units
WIP