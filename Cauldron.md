Fluid and Item crafting. The cauldron is crafted from iron and stone, has a lid to protect the current contents, and a _Cauldron Ladle_ for removing items and checking on the current status of the contents.

By default either Ovis Atre wool or a vanilla sponge can be used to remove unwanted fluids from the cauldron.

![](https://i.imgur.com/NcSwRRV.png)

Recipes require a heat source placed below the Cauldron, fire, lava or a similar block. A drain can sit between 
the cauldron and heat source, allowing heat to be effectively shut off when the drain is closed. Once a cauldron has become hot enough to produce a recipe it will begin to emit steam-like particles.

Item Ingredients are thrown in-world into the top of an open cauldron, they can be added at anytime, however leaving unused items in a heated cauldron for too long will result in the items being cooked into Cauldron Slag, a waste product. A lid is available to prevent player or item interaction with the cauldron contents.

Over time Cauldron Slag will build up in unused ingredient slots, in addition ingredients that do not match a recipe will eventually cook into slag themselves.

The Cauldron Ladle is an item crafted from various types of wood that when sneak-clicked on the side of the cauldron will display the current heat and status of the cauldron's contents. like wise sneak-clicking on the top will either remove a finished item, or fish randomly for ingredient items that may have been added.

JEI Support, Recipe Example

![](https://i.imgur.com/eRE7J6e.png)

_Cauldron Recipes require at the very least an input fluid, and in turn can consume that fluid as part of the recipe or convert that fluid into a new output fluid. In addition the cauldron can hold up to four slots of input items, with two possible output slots._

_[Craft Tweaker Support](https://github.com/An-Sar/PrimalCore/wiki/CraftTweaker:-Cauldron)_

_**Related Configs:**_
 * **FLUID_SPONGE_ITEMS** _Defines a list of items that can be uses to remove unwanted fluid from either a cauldron or barrel_
 * **CAULDRON_TICK_RATE** _Determines how quickly the cauldron updates_
 * **CAULDRON_HEAT_UP** _Amount that cauldron heat is incremented on each update with a valid heat source_
 * **CAULDRON_COOL_DOWN** _Amount that cauldron heat is decreased on each update without a valid heat source_
 * **CAULDRON_SLAG_CHANCE** _Chance of items left in a cauldron turning into Cauldron Slag_
 * **CAULDRON_SMOKE_CHANCE** _Chance of a cauldron producing smoke when a recipe completes_
 * **CAULDRON_RECIPE_MODIFIER** _Modifier that gets added to the base cook chance for all cauldron recipes_
 * **CAULDRON_ACCEPT_ANY_ITEM** _Cauldrons will accept any item as opposed to only items that are contained in a recipe_