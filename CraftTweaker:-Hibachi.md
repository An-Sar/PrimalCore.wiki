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
);
```

Removing Recipes, currently this is done through the recipe name

```

mods.primal.Hibachi..removeAll()

mods.primal.Hibachi.removeRecipe(String recipe_name);

```

**_Existing Recipe Names_** 
```
recipe name          = output item
------------------------------------
vanilla_beef         = Items.COOKED_BEEF
vanilla_pork         = Items.COOKED_PORKCHOP
vanilla_mutton       = Items.COOKED_MUTTON
vanilla_chicken      = Items.COOKED_CHICKEN
vanilla_rabbit       = Items.COOKED_RABBIT
vanilla_fish_salmon  = Items.COOKED_FISH
vanilla_fish_cod     = Items.COOKED_FISH
vanilla_fish_clown   = Primal.FISH_CLOWN_COOKED
vanilla_fish_puffer  = Primal.FISH_PUFFER_COOKED
meat_bear            = Primal.BEAR_MEAT_COOKED
meat_horse           = Primal.HORSE_MEAT_COOKED
meat_llama           = Primal.LLAMA_MEAT_COOKED
meat_pigman          = Primal.PIGMAN_MEAT_COOKED
meat_bat             = Primal.MEAT_COOKED_BAT
meat_steppe_wolf     = PrimalAPI.Items.WOLF_MEAT_COOKED
meat_ovis_atre       = PrimalAPI.Items.OVIS_MEAT_COOKED
meat_gator           = Primal.GATOR_MEAT_COOKED
meat_shark           = Primal.SHARK_MEAT_COOKED
corn_cob             = Primal.CORN_COB_COOKED
valus_melon          = Primal.VALUS_BREAD
ground_corn          = Primal.CORN_BREAD
ground_wheat         = Items.BREAD
daucus_root          = Primal.DAUCUS_MURN_ROOT_COOKED
netherwart           = Primal.NETHER_WART_COOKED
red_mushroom         = Primal.MUSHROOM_COOKED
brown_mushroom       = Primal.MUSHROOM_COOKED
sinuous_spores       = Primal.SINUOUS_RESIN
clay_terra_clump     = Primal.TERRACOTTA_BRICK
clay_cinis_clump     = Primal.CINISCOTTA_BRICK
```



