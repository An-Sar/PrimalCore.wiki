**_Drying Rack_**
`mods.primal.DryingRack.removeRecipe(String recipe_name);`

`mods.primal.DryingRack.addRottingRecipe(String recipe_name, int dry_time, int rot_chance, IItemStack input_item, IItemStack rot_output, IItemStack output>);`

Non-Rotting recipes provide short-hand for skipping the rot output and chance values, these recipes always produce the successful output:
`mods.primal.DryingRack.addNonRottingRecipe(String recipe_name, int dry_time, IItemStack input IItemStack output);`

