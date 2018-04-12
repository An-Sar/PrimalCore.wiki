### **_Drying Rack_**

_Rotting Recipes_

```
mods.primal.DryingRack.addRottingRecipe(
    String recipe_name, 
    int dry_time, 
    int rot_chance, 
    IIngredient input_item, 
    IItemStack rot_output, 
    IItemStack output
>);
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

Removing Recipes, currently this is done through the recipe name

```

mods.primal.DryingRack.removeRecipe(String recipe_name);

```
