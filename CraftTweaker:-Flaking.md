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

Removing Recipes, currently this is done through the recipe name

```

mods.primal.Flake.removeAll();

mods.primal.Flake.removeRecipe(String recipe_name);

```

**_Existing Recipe Names_**

```
recipe name     = output item
------------------------------------------
red_flint	  	= Primal.FLINT_FLAKE // input is Vanilla Food Pantry Red Flint
flint		  	= Primal.FLINT_FLAKE
flint_flake	  	= Primal.FLINT_POINT
quartz		  	= Primal.QUARTZ_FLAKE
quartz_flake  	= Primal.QUARTZ_POINT
emerald		  	= Primal.EMERALD_FLAKE
emerald_flake 	= Primal.EMERALD_POINT
diamond		  	= Primal.DIAMOND_FLAKE
diamond_flake 	= Primal.DIAMOND_POINT   
opal		  	= Primal.OPAL_FLAKE
opal_flake		= Primal.OPAL_POINT
obsidian_shard 	= Primal.OBSIDIAN_FLAKE
obsidian_flake	= Primal.OBSIDIAN_POINT
bone			= Primal.BONE_FLAKE
bone_sharp		= Primal.BONE_FLAKE
bone_flake		= Primal.BONE_POINT
```
recipe name     = output item
------------------------------------------