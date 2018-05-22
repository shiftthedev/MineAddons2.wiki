### Info
mods.mineaddons.ForgottenAnvil

### Add Anvil Recipe
addTableRecipe(  
IItemStack output, IItemStack input, IItemStack ingredient,   
@Optional int materialCost, @Optional int expCost, @Optional boolean shouldDestroy)  

> addTableRecipe(<<minecraft:dirt:0>> * 2, <<minecraft:gravel>>, <<minecraft:diamond>>);
addTableRecipe(<<minecraft:dirt:0>> * 2, <<minecraft:gravel>>, <<minecraft:diamond>>, 1);
addTableRecipe(<<minecraft:dirt:0>> * 2, <<minecraft:gravel>>, <<minecraft:diamond>>, 1, 10);
addTableRecipe(<<minecraft:dirt:0>> * 2, ,<minecraft:gravel>>, <<minecraft:diamond>>, 1, 10, false);


### Remove Anvil Recipe
removeAnvilRecipe(IItemStack output)  

> removeAnvilRecipe(<<minecraft:stone:0>> * 2);