**block_hardness** _is the minimum required hardness of the block used in-world, for example normal smooth stone has a hardness of 1.5F_

**flake_difficulty** _is the chance that a given flaking attempt will succeed and process the input item_ 

**failure_chance** _is the chance of a successful flaking attempt failing and resulting in the loss of the input item without anything returned as output_

It is possible to supply multiple output items

```
mods.primal.Flake.addRecipe(
    String recipe_name, 
    float block_hardness, 
    float flake_difficulty, 
    float failure_chance, 
    IIngredient input, 
    IItemStack... output
);
```

_Removing Recipes, currently this is done through the recipe name, it should be full form modid:recipe_name_

```

mods.primal.Flake.removeAll();

mods.primal.Flake.removeRecipe(String recipe_name);

```


_Existing Recipe Names can be printed to the chat/console through an in-game command_

```

/primal recipes flaking

```