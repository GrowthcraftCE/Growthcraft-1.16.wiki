# Growthcraft Cellar

## Growthcraft Cellar Devices

Brew Kettle

Brew Kettle Lid

Fermentation Barrel

Culture Jar

Fruit Press

## Growthcraft Cellar Trees

Cork Wood (Log)
Cork Wood (Stripped Log)
Cork Tree Sapling
Cork Tree Leaves
Cork Tree Bark

## Yeast
In order to ferment a fluid you must use the right yeast. While yeast can be found randomly by harvesting flowers throughout the world, you can grow yeast using a heated culture jar and a fluid that helps the yeast grow.

| Fluid | Yeast |
| ----- | ----- |
| Wort | Brewer’s Yeast |
| Wort | Lager Yeast |
| Grape Juice | Bayanus Yeast |

## Ferment Barrel Recipes
Growthcraft Cellar Ferment Barrel recipes are all defined in the data pack via recipe JSON files. This allows for flexibility via custom data packs.

```
{
  "type": "growthcraft_cellar:ferment_barrel_recipe",
  "processing_time": 1200,
  "ingredient_item": {
    "item": "growthcraft_cellar:yeast_brewers",
    "count": 1
  },
  "ingredient_fluid": {
    "fluid": "growthcraft_cellar:golden_wort_fluid",
    "amount": 1000
  },
  "result": {
    "fluid": "growthcraft_cellar:ipa_ale_fluid",
    "amount": 1000
  },
  "bottle": {
    "item": "growthcraft_cellar:potion_ale"
  },
  "effects": [
    {
      "effect": "minecraft:haste",
      "duration": 400,
      "amplifier": 1
    }
  ],
  "color": "0xF6D02E"
}
```

#### type
The recipe serializer for the ferment barrel is `growthcraft_cellar:ferment_barrel_recipe`
#### processing_time
How long it will take to process the amount of fluid defined in the `ingredient_fluid` element. This is based on ticks. Depending on server performance, there are 20 ticks per second. The default recommended value for one bucket (1000mb) is 1200 ticks.