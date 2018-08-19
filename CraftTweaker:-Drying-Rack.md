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

Removing Recipes, currently this is done through the recipe name

```

mods.primal.DryingRack.removeAll()

mods.primal.DryingRack.removeRecipe(String recipe_name);

```

_**Existing Recipe Names**_

```
recipe name              = output item
------------------------------------------------
thatching 				 = Primal.THATCHING_DRY
corn_stalk 				 = Primal.CORN_STALK_DRY
valus_stalk 			 = Primal.VALUS_STALK_WITHERED
daucus_murn_fronds 		 = Primal.DAUCUS_MURN_WITHERED
plant_fiber_pulp 		 = Primal.PLANT_PAPYRUS
nether_fiber_pulp 		 = Primal.NETHER_PAPYRUS
clay_terra_clump		 = Primal.TERRACOTTA_BRICK
clay_cinis_clump		 = Primal.CINISCOTTA_BRICK
hide_raw 				 = Primal.HIDE_SPOILED / Primal.HIDE_DRIED
hide_salted				 = Primal.HIDE_SPOILED / Primal.HIDE_DRIED
hide_tanned				 = Items.LEATHER
hide_raw_pigman			 = Primal.PIGMAN_HIDE_SPOILED / Primal.PIGMAN_HIDE_DRIED
hide_salted_pigman		 = Primal.PIGMAN_HIDE_SPOILED / Primal.PIGMAN_HIDE_DRIED
hide_tanned_pigman		 = Primal.PIGMAN_LEATHER  
fish_cod_raw			 = Primal.FISH_COD_ROTTEN / Primal.FISH_COD_DRIED
fish_cod_salted			 = Primal.FISH_COD_ROTTEN / Primal.FISH_COD_CURED
fish_salmon_raw			 = Primal.FISH_SALMON_ROTTEN / Primal.FISH_SALMON_DRIED
fish_salmon_salted		 = Primal.FISH_SALMON_ROTTEN / Primal.FISH_SALMON_CURED
fish_clown_raw			 = Primal.FISH_CLOWN_ROTTEN / Primal.FISH_CLOWN_DRIED
fish_clown_salted		 = Primal.FISH_CLOWN_ROTTEN / Primal.FISH_CLOWN_CURED
fish_puffer_raw			 = Primal.FISH_PUFFER_ROTTEN / Primal.FISH_PUFFER_DRIED    
fish_puffer_salted		 = Primal.FISH_PUFFER_ROTTEN / Primal.FISH_PUFFER_CURED
fish_lava_worm_raw		 = Primal.FISH_LAVA_WORM_ROTTEN / Primal.FISH_LAVA_WORM_DRIED    
fish_lava_worm_salted 	 = Primal.FISH_LAVA_WORM_ROTTEN / Primal.FISH_LAVA_WORM_CURED
fish_lava_crawdad_raw	 = Primal.FISH_LAVA_CRAWDAD_ROTTEN / Primal.FISH_LAVA_CRAWDAD_DRIED
fish_lava_crawdad_salted = Primal.FISH_LAVA_CRAWDAD_ROTTEN / Primal.FISH_LAVA_CRAWDAD_CURED
meat_horse_raw			 = Primal.MEAT_ROTTEN_HORSE / Primal.MEAT_DRIED_HORSE
meat_steppe_wolf_raw	 = Primal.MEAT_ROTTEN_WOLF / Primal.MEAT_DRIED_WOLF
meat_bear_raw			 = Primal.MEAT_ROTTEN_BEAR / Primal.MEAT_DRIED_BEAR
meat_llama_salted		 = Primal.MEAT_ROTTEN_LLAMA / Primal.MEAT_CURED_LLAMA
meat_shark_raw			 = Primal.MEAT_ROTTEN_SHARK / Primal.MEAT_DRIED_SHARK_MEAT
meat_shark_salt			 = Primal.MEAT_ROTTEN_SHARK / Primal.MEAT_CURED_SHARK
meat_gator_raw			 = Primal.MEAT_ROTTEN_GATOR
meat_gator_salted		 = Primal.MEAT_ROTTEN_GATOR / Primal.MEAT_CURED_GATOR
meat_pigman_raw			 = Primal.MEAT_ROTTEN_PIGMAN / Primal.MEAT_DRIED_PIGMAN
meat_pigman_salted		 = Primal.MEAT_ROTTEN_PIGMAN / Primal.MEAT_CURED_PIGMAN 
```