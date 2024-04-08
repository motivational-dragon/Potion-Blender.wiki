# Creating cauldron recipes
### Creating a datapack
The first thing users need to do to create recipes is creating the basic datapack structure for custom recipes. 
1. Create a new file and rename it to pack.mcmeta (! Make sure to change the file type to .mcmeta)
2. After that edit it and add the following lines of code for your datapack to be recognized.
<div align="center">

| Version      | Value |
| ------------- | ------------- |
| 1.16.2–1.16.5 | 6             |
| 1.17.x       | 7             |
| 1.18.2       | 8             |
| 1.19.2       | 9             |
| 1.20.1       | 15            |

</div>

> Use this table as a reference for the possible values for the ``pack_format`` parameter



```JSON
{
	"pack":{
		"pack_format":15,
		"description":"A short description on your pack"
		}
}
```

3. Now, create the following file structure: ``data\potionblender\recipes\your_recipe_name.json``
4. Inside your new recipe.json file you can use the following recipe example as a basis:

<details>

<summary>Example 1</summary>

```JSON
{
  "type" : "potionblender:potion_blending",
  "brewingTime" : 140,
  "usePotionMergingRules": false,
  "color": 29999680,
  "isOrdered": true,
  "ingredients": [
    {
      "item": "minecraft:melon_slice"
    },
    {
      "item": "minecraft:gold_nugget"
    }
  ],
  "output" : {
    "item" : "minecraft:glistering_melon_slice",
    "count" : 1
  }
}
```

</details>

<details>

<summary>Example 2</summary>

```JSON
{
  "type" : "potionblender:potion_blending",
  "brewingTime" : 140,
  "usePotionMergingRules": false,

  "color": 16711680,
  "isOrdered": false,
  "ingredients": [
    {
      "item": "minecraft:apple"
    },
    {
      "item": "minecraft:gold_nugget"
    }
  ],
  "output" : {
    "item" : "minecraft:golden_apple",
    "count" : 1
  }
}
```

</details>

<div align="center">

| Argument | Info |
|----------|------|
|``brewingTime``| Recipe brewing time, measured in ticks, between 0 - Integer.MAX_VALUE |
|``usePotionMergingRules``| Whether to merge Potion Effects in one single potion (True/False) |
|``color``| Color that should be displayed on the cauldron texture, uses HEX value |
|```isOrdered``| Whether the order of items inserted by the player matter on the recipe |
|``ingredients``| An array containing the ingredients, max limit is currently arbitrary at 8 |

</div>
