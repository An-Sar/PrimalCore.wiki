
#mods.primal.DryingRack.removeRecipe("hide_tanned_pigman");
#mods.primal.Hibachi.removeRecipe("wolf_meat");
#mods.primal.Flake.removeRecipe("flint");

#mods.primal.DryingRack.addNonRottingRecipe("mud_to_diamonds", 6, <primal:mud_clump>, <minecraft:diamond>);
#mods.primal.DryingRack.addNonRottingRecipe("rocks_to_diamonds", 6, <ore:rock>, <minecraft:diamond>);

#mods.primal.Hibachi.addNonBurningRecipe("beef_for_dinner", 6, <minecraft:beef>, <minecraft:cooked_beef>);

#mods.primal.Flake.addRecipe("rocks_for_diamonds", 1.5F, 0.45F, 0.9F, <ore:rock>, <minecraft:diamond>);
#mods.primal.Flake.addRecipe("diamonds_for_rocks", 1.5F, 0.45F, 0.9F, <minecraft:diamond>, <primal:rock_stone>, <primal:rock_andesite>);
#mods.primal.Flake.addRecipe("dye_1", 1.5F, 0.45F, 0.9F, <minecraft:red_flower>, <minecraft:dye:1>);

mods.primal.DryingRack.addNonRottingRecipe("dirt_to_diamonds", 2, <minecraft:dirt>, <minecraft:diamond_block>);
mods.primal.Hibachi.addNonBurningRecipe("dirt_to_diamonds", 2, <minecraft:dirt>, <minecraft:diamond_block>);
