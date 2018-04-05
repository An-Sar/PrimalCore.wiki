Drying Racks are crafted from a variety of wood types. They will accept up to four items with a valid recipe at a time. Recipes can produce a successful "dry" output or a failed rotten version of the item.

The success rate of drying recipes is affected by the surrounding environment, darkness, rain, or placing the rack directly adjacent to a water source increases the chance of rotten items. A heat source, or strong light and the absence of the rot modifiers will improve the chance of successful drying. 

_The positive modifiers do not stack, the rack is either bonused or drying or not._

![](https://i.imgur.com/ZLolv08.png)

***
_**Interaction:**_
 * **Adding and Removing Items** _clicking on the top of the rack in a 2x2 grid will allow placing and removing items_

_**Related Configs:**_
 * **DRYING_RACK_TICK_RATE** _controls the base number of ticks the block will use when scheduling an update_
 * **DRYING_RACK_DRY_TIME_MODIFIER** _% modifier to adjust recipe times_
 * **DRYING_RACK_ROT_MODIFIER** _chance modifier recipe has to produce a rotted item_

_**CraftTweaker Support:**_
`
    mods.primal.DryingRack.removeRecipe("recipe_name");
    
    mods.primal.DryingRack.addNonRottingRecipe("recipe_name", int_dry_time, <input_item>, <output_item>);
    
    mods.primal.DryingRack.addRottingRecipe("recipe_name", int_dry_time, int_rot_chance, <input_item>, <rot_item>, <output_item>);
`