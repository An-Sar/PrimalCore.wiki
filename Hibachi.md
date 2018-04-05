
***
_**Interaction:**_
 * **Adding and Removing Items** _clicking on the top of the hibach in a 2x2 grid will allow placing and removing items, like wise, fuel is added by clicking the lower compartment_
 * **Lighting and Extinguishing** _clicking the lower compartment with a fire source item, such as flint and steel will lite the hibachi causing it to begin consuming fuel, the fire can be put out by clicking the slot at any time, similar to torches_

_**Related Configs:**_
 * **HIBACHI_TICK_RATE** _controls the base number of ticks the block will use when scheduling an update_
 * **DRYING_RACK_DRY_TIME_MODIFIER** _% modifier to adjust recipe times_
 * **DRYING_RACK_ROT_MODIFIER** _chance modifier recipe has to produce a rotted item_

_**CraftTweaker Support:**_

`mods.primal.Hibachi.removeRecipe("recipe_name");`

`mods.primal.Hibachi.addNonBurningRecipe("recipe_name", int_cook_time, <input_item>, <output_item>);`

_burning recipes are not currently implemented_
`
mods.primal.Hibachi.addBurningRecipe("recipe_name", int_cook_time, int_burn_chance, <input_item>, <burn_item>, <output_item>);`
