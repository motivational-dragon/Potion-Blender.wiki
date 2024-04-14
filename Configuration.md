Updating the config on an existing world should be avoided, as it cause desync with existing cauldron. Howether in practice replacing the cauldron seams to fix the issues.

# Since version 3.0.0
3.0.0 deprecated a lot of hardcoded value and introduced a recipe type for cauldron.

The config is in .minecraft/config/potionblender/potion_blender_config.json
```
    configVersion: DO NOT TOUCH. This value is managed by the mod
    cauldron_inventory_size: How many items you can put in the cauldron (4 by default). Value higher than 5 break JEI GUI but will work nevertheless.
```
Adding recipe is accomplished with data pack (see [recipe](https://github.com/motivational-dragon/Potion-Blender/wiki/Recipes))

# Since version 2.0.0

The config is in .minecraft/config/potionblender/potion_blender_config.json
```
    configVersion: DO NOT TOUCH. This value is managed by the mod
    maxNbOfEffects : the maximum number of potions you can combine in a single brew
    brewbrewingTime: the delay in tick before brewing the potion (default to 140 ticks or 7s)
    normalPotionIngredient, splashPotionIngredient, lingeringPotionIngredient define the ingredient corresponding to each potion. Make sure to type the name right, or you will get a warning, and the item will not be recognized.
```
Here is the default configuration:
``` json
{
  "configVersion": 1,
  "maxNbOfEffects": 3,
  "brewingTime": 140,
  "normalPotionIngredient": "minecraft:nether_wart",
  "splashPotionIngredient": "minecraft:gunpowder",
  "lingeringPotionIngredient": "minecraft:dragon_breath"
}
```
# Prior to version 2.0.0

The configuration file is in your .minecraft/potionblender/potion_blender_config.json

The configurable options are:
```
 max_effects: The maximum number of potions in a cauldron. Be careful when updating this value in an existing world, as it may cause desync on an already placed cauldron.
```
</details>