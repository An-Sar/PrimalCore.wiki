_Cauldron Recipes require at the very least an input fluid, and in turn can consume that fluid as part of the recipe or convert that fluid into a new output fluid. In addition the cauldron can hold up to four slots of input items, with two possible output slots._

_The input and output items are passed as arrays and should be encased within [], only four input and two output entries will be uses, overrsized arrays should just ignore the extra items._

```
mods.primal.Cauldron.addRecipe(
    String recipe_name, 
    float cook_chance, 
    ILiquidStack fluid_input, 
    ILiquidStack fluid_output, 
    IIngredient[] item_inputs, 
    IItemStack[] item_outputs
);
```

_Removing Recipes, currently this is done through the recipe name_

```
mods.primal.Cauldron..removeAll()

mods.primal.Cauldron.removeRecipe(String recipe_name);

```

**_Existing Recipe Names_**

```
recipe name          = output item
------------------------------------

cauldron_paraffin
cauldron_boiling_bitumen
cauldron_tannin
cauldron_urushi
cauldron_brine_dust_salt
cauldron_bitumen_clumps
cauldron_waste
cauldron_quartz_vitrified
cauldron_boiled_leather
cauldron_hide_tanned_dried
cauldron_hide_tanned_pigman
cauldron_slime_magmacream
cauldron_magmacream_molten
cauldron_slime_muck
cauldron_muck_molten
cauldron_muck
cauldron_mud_dirt
cauldron_mud_nether_earth
cauldron_muck_magmacream
cauldron_cinis_clump_conversion
cauldron_cinis_block_conversion
cauldron_soulsand_conversion
cauldron_sand_conversion
cauldron_nether_earth_conversion
cauldron_dirt_conversion
cauldron_ovis_milk_conversion
cauldron_stick_from_lacquer
cauldron_stick_from_corypha
cauldron_plank_from_corypha
cauldron_plank_from_lacquer
cauldron_cow_cheese
cauldron_ovis_atre_cheese
cauldron_daucus_murn
cauldron_cooked_mushroom_red
cauldron_cooked_mushroom_brown
cauldron_cooked_netherwart
cauldron_boiled_egg
cauldron_boiled_potato
cauldron_soul_glass_magma
cauldron_lacquer_plank_yew
cauldron_lacquer_plank_corypha
cauldron_lacquer_plank_vanilla
cauldron_lacquer_planks
cauldron_lacquer_stick_wood
cauldron_lacquer_stick_yew
cauldron_lacquer_stick_corypha
cauldron_obsidian_water
cauldron_obsidian_lava
cauldron_ice_to_water
cauldron_ancient_ice_to_water
cauldron_ancient_ice_chunk_to_water
cauldron_snow_to_water
cauldron_snow_ball_to_water
cauldron_magma_to_fluid
cauldron_stone_to_lava
cauldron_pig_iron_filler_recipe
cauldron_magnetite_filler_recipe
cauldron_quartz_lens_filler_recipe
cauldron_tool_test


```