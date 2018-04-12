_Non-Burning Recipes provide short-hand for skipping the burn output and chance values, these recipes always produce the successful output:_

```
mods.primal.Hibachi.addNonBurningRecipe(
    String recipe_name, 
    int cook_time, 
    IIngredient input,
    IItemStack output
);
```

_Currently burning recipes are not implemented, but in theory it will function in a similar manner to Drying recipes that have a chance of producing rotten items_

```
mods.primal.Hibachi.addBurningRecipe(
    String recipe_name, 
    int cook_time, 
    int burn_chance, 
    IIngredient input_item, 
    IItemStack rot_output, 
    IItemStack output
>);
```

Removing Recipes, currently this is done through the recipe name

```

mods.primal.Hibachi.removeRecipe(String recipe_name);

```
