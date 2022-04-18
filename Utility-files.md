# Introduction
These files contain useful functions which can be used in any of your scripts. The files under the [util](https://github.com/gba1990/PopulousBetaAIFramework/tree/master/util) folder are the following files:

* Commands.lua
* EventManager.lua
* FrameworkMath.lua
* Functional.lua
* IngameLogger.lua
* UtilPThings.lua
* UtilRefs.lua
* Utils.lua

Now a list of the use of the files is explained as well as any dependencies to other files from the framework (no dependencies on modules are listed), which can be used if you just want to load a single util file instead of the whole framework.

# Explanation of each file
## Commands.lua
Dependencies: Utils.lua

Mainly copy-pasted from War of the Gods. Contains functions which create commands for the persons.

## EventManager.lua
Dependencies: none

As explained on the file itself:

    Events are only fired onced. So, if you have two OnTurn() only one will work.
    This module is a work arround to that:
    The function you want to execute is "subscribed" to the method (subscribe_OnTurn(myFunc)), and when OnTurn() gets executed in here, it will call your method.
    It does not guarantee the order in which the functions are called, but priorities can be implemented if needed.

    Remember not to write another event function somewhere else, as they override each other.

The methods also allow for unsusbcribing your functions, so, you may subscribe to the OnTurn something, and later on (eg: the tribe dies) you can unsusbscribe it so it no longer gets executed

## FrameworkMath.lua
Dependencies: Utils.lua

Contains miscelaneous mathematical related functions, eg: calculateSpellRangeFromPosition, isWaterBetweenPoints, furthestInlandPointTowardsAngle.

## Functional.lua
Dependencies: none

Source: https://github.com/jhoonb/functional-lua

	Functional.lua is a module written in Lua which
	implements some functional programming features
	such as map, filter, reduce, any, all
	(of Haskell and Python) with feature range and
	rangerandom (inspired by Python) to generate lists
	(without support list comprehensions), and replicate 
	to repeat elements of lists (itertools repeat the Python).

## IngameLogger.lua
Dependencies: Utils.lua, EventManager.lua

Displays messages onto the screen as a log. Can also be used to mark with an effect a point in the map or a circle in order to see areas/ranges of stuff.

## UtilPThings.lua
Dependencies: FrameworkMath.lua

Copy-pasted from War of the Gods.

Provides the 'PThing' table which enables/disables spells and buildings for players as well as give/remove single shot spells.

## UtilRefs.lua
Dependencies: none

Copy-pasted from War of the Gods.

## Utils.lua
Dependencies: none

Many functions, eg: create_Coord2D(x, y), randomItemFromTable, shuffle(table), markBuildingToDismantle, placePlan(coordinates, bldg_model, owner, orientation), isPersonDismantlingBuilding(personThing, buildingThing)...