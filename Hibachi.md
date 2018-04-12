The Hibachi can be used to cook various items, the functionality is very similar to the [Drying Racks](https://github.com/An-Sar/PrimalCore/wiki/Drying-Racks) with the addition of fuel.

Hibachi must be stocked with fuel and lit by way of a fire source, in similar manner to torches or lanterns. Once lit, valid items will cook over time, slower than the vanilla furnace but faster than the primal [Drying Racks](https://github.com/An-Sar/PrimalCore/wiki/Drying-Racks).

![](https://i.imgur.com/soJsOYX.png)

_**Recipes**_

_some hibachi recipes will have a chance of producing a burned version of the output item, such as burned meat. other recipes will always produce the successful output. This feature is not currently implemented_

_[Craft Tweaker Support](https://github.com/An-Sar/PrimalCore/wiki/CraftTweaker:-Hibachi)_

***
_**Interaction:**_
 * **Adding and Removing Items** _clicking on the top of the hibach in a 2x2 grid will allow placing and removing items, like wise, fuel is added by clicking the lower compartment_
 * **Lighting and Extinguishing** _clicking the lower compartment with a fire source item, such as flint and steel will lite the hibachi causing it to begin consuming fuel, the fire can be put out by clicking the slot at any time, similar to torches_

_**Related Configs:**_
 * **HIBACHI_TICK_RATE** _controls the base number of ticks the block will use when scheduling an update_
 * **HIBACHI_COOK_TIME_MODIFIER** _% modifier to adjust recipe cook time_
 * **HIBACHI_FUEL_TIME_MODIFIER** _% modifier to adjust fuel burn time_

_**CraftTweaker Support:**_

`mods.primal.Hibachi.removeRecipe("recipe_name");`

`mods.primal.Hibachi.addNonBurningRecipe("recipe_name", int_cook_time, <input_item>, <output_item>);`

_burning recipes are not currently implemented_
`
mods.primal.Hibachi.addBurningRecipe("recipe_name", int_cook_time, int_burn_chance, <input_item>, <burn_item>, <output_item>);`
