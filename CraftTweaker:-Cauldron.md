_Cauldron Recipes require at the very least an input fluid, and in turn can consume that fluid as part of the recipe or convert that fluid into a new output fluid. In addition the cauldron can hold up to four slots of input items, with two possible output slots._

## This is getting updated in the next release, check back soon for details

```
mods.primal.Cauldron.addRecipe(
    String recipe_name, 
    float cook_chance, 
    ILiquidStack fluid_input, 
    ILiquidStack fluid_output, 
    IIngredient item_input_1, 
    IIngredient item_input_3, 
    IIngredient item_input_3, 
    IIngredient item_input_4, 
    IItemStack item_output_1, 
    IItemStack item_output_2
);
```

Removing Recipes, currently this is done through the recipe name

```

mods.primal.Cauldron.removeRecipe(String recipe_name);

```

**_Existing Recipe Names_**

```

```