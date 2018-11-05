_Cook Time is the number of block updates that the recipe will take to complete, the actual game time will be influenced by the HIBACHI_TICK_RATE config value which in turn determines how many ticks between updates_

_Non-Burning Recipes provide short-hand for skipping the burn output and chance values, these recipes always produce the successful output:_

```
mods.primal.Hibachi.addRecipe(
    String recipe_name, 
    int cook_time, 
    IIngredient input,
    IItemStack output
);
```

_Removing Recipes, currently this is done through the recipe name, it should be full form modid:recipe_name_

```

mods.primal.Hibachi..removeAll()

mods.primal.Hibachi.removeRecipe(String recipe_name);

```

_Existing Recipe Names can be printed to the chat/console through an in-game command_

```

/primal recipes hibachi

```


