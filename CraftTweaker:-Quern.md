_Quern Recipes require at the very least one input item_

_The input and output items are passed as arrays and should be encased within [], only four input and two output entries will be uses, overrsized arrays should just ignore the extra items._

_Work Time is the number of quern rotations required to complete the recipe_

```
mods.primal.Quern.addRecipe(
    String recipe_name, 
    int work_time, 
    IIngredient[] item_inputs, 
    IItemStack[] item_outputs
);
```

_Removing Recipes, currently this is done through the recipe name, it should be full form modid:recipe_name_

```

mods.primal.Quern.removeAll()

mods.primal.Quern.removeRecipe(String recipe_name);

```

_Existing Recipe Names can be printed to the chat/console through an in-game command_

```

/primal recipes quern

```