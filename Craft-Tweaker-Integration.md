### Anvil Recipe
mods.mineaddons.ForgottenAnvil

### Add Anvil Recipe
addAnvilRecipe(  
IItemStack output, IItemStack input, IItemStack ingredient,   
@Optional int materialCost, @Optional int expCost, @Optional boolean shouldDestroy)  

> addAnvilRecipe(<<minecraft:dirt:0>> * 2, <<minecraft:gravel>>, <<minecraft:diamond>>);
addAnvilRecipe(<<minecraft:dirt:0>> * 2, <<minecraft:gravel>>, <<minecraft:diamond>>, 1);
addAnvilRecipe(<<minecraft:dirt:0>> * 2, <<minecraft:gravel>>, <<minecraft:diamond>>, 1, 10);
addAnvilRecipe(<<minecraft:dirt:0>> * 2, <<minecraft:gravel>>, <<minecraft:diamond>>, 1, 10, false);

### Remove Anvil Recipe
removeAnvilRecipe(IItemStack output)  

> removeAnvilRecipe(<<minecraft:stone:0>> * 2);


### Mob Convertion
mods.mineaddons.MobConversion

### Add Convertion
addMob(String originalMob, String convertedMob, String waterType)

>addMob("minecraft:blaze", "thermalfoundation:blitz", "sacred");

### Remove Convertion
removeMob(String orignalMob, String waterType)