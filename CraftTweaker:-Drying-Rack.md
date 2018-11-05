_Dry Time is the number of block updates that the recipe will take to complete, the actual game time will be influenced by the DRYING_RACK_TICK_RATE config value which in turn determines how many ticks between updates_

_Rotting Recipes_

```
mods.primal.DryingRack.addRottingRecipe(
    String recipe_name, 
    int dry_time, 
    int rot_chance, 
    IIngredient input_item, 
    IItemStack rot_output, 
    IItemStack output
);
```

_Non-Rotting Recipes provide short-hand for skipping the rot output and chance values, these recipes always produce the successful output:_

```
mods.primal.DryingRack.addNonRottingRecipe(
    String recipe_name, 
    int dry_time, 
    IIngredient input,
    IItemStack output
);
```

_Removing Recipes, currently this is done through the recipe name, it should be full form modid:recipe_name_

```

mods.primal.DryingRack.removeAll()

mods.primal.DryingRack.removeRecipe(String recipe_name);

```

_Existing Recipe Names can be printed to the chat/console through an in-game command_

```

/primal recipes drying

```