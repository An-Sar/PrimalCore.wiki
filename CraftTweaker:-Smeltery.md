_Smelter Recipes require at the very least one input item, fuel is assumed to be included as one of the input ingredients, there logic here is that smelting different ore types etc the specific fuel (ie: charcoal/carbon) is itself an important ingredient. This seems to make sense in the context of metallic ores, but also allows a certain flexibility in the case of custom recipes._

_The input and output items are passed as arrays and should be encased within [], only four input and two output entries will be uses, overrsized arrays should just ignore the extra items._

```
mods.primal.Smelter.addRecipe(
    String recipe_name, 
    int cook_time, 
    IIngredient[] item_inputs, 
    IItemStack[] item_outputs
);
```

_Removing Recipes, currently this is done through the recipe name_

```

mods.primal.Smelter.removeAll()

mods.primal.Smelter.removeRecipe(String recipe_name);

```

**_Existing Recipe Names_**

```
recipe name          = output item
------------------------------------
bone_ash             = Bone Ash
wolf_ash             = Wolf Ash
yew_ash              = Yew Ash
ironwood_ash         = Ironwood Ash
soul_residue         = Nether Brick
bog_iron             = Pig Iron Nugget
magnetite_ore        = Wootz Nugget
soul_sand            = Soul Glass
satetsu_poor_glass   = Iron Glass
satetsu_fair_glass   = Iron Glass
satetsu_good_glass   = Iron Glass
satetsu_high_glass   = Iron Glass
satetsu_pure_glass   = Iron Glass

```