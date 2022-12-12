You can add new spheres using data packs. For this you will have to add a new json file in the directory `data/<your_pack_name>/starry_skies/spheres`. All of [Starry's builtin spheres](https://github.com/DaFuqs/StarrySky/tree/2.0.0-1.19.2/src/main/resources/data/starry_skies/starry_skies/spheres) are added this way, too, so you can use those as a handy reference.

Let's take a look at one of the builtin spheres, the [sand sphere](https://github.com/DaFuqs/StarrySky/blob/2.0.0-1.19.2/src/main/resources/data/starry_skies/starry_skies/spheres/overworld/essential/sand.json) that is supported by sandstone in it's bottom layer:

```json
{
	"generation_group": "starry_skies:overworld/essential",
	"generation_weight": 4.0,
	"min_size": 5,
	"max_size": 13,
	"type": "starry_skies:modular",
	"type_data": {
		"main_block": "minecraft:sand",
		"bottom_block": "minecraft:sandstone"
	},
	"decorators": {
		"starry_skies:cactus": 0.3,
		"starry_skies:dead_grass": 0.3,
		"starry_skies:x_spot_desert_pyramid": 0.1
	},
	"spawns": [
		{
			"type": "minecraft:rabbit",
			"chance": 0.5,
			"min_count": 2,
			"max_count": 3
		}
	]
}
```

Since it's json file is included via the path `/data/starry_skies/starry_skies/spheres/overworld/essential/sand.json`, it's Sphere-ID will be `starry_skies:overworld/essential/sand`. This ID is used, for example, in advancements. Or you can use this ID to locate the closest sand sphere by using the command `/starry_skies_sphere starry_skies:overworld/essential/sand`.

On to the other properties:
* `generation_group`: the [group](https://github.com/DaFuqs/StarrySky/wiki/Adjusting-Generation-Probabilities) this sphere generates in. The `overworld/essential` group is always found in the overworld Starry Skies dimension, with high frequency (this generation group has a high weight and just a few spheres mapped to it)
* `generation_weight`: the generation probability this sphere has in the `overworld/essential` group. Spheres with a higher weight will generate more frequently
* `min_size`: the min size this sphere can generate with
* `max_size`: the max size this sphere can generate with
* `type`: the type of this sphere. This defines how the sphere will look. See below
* `type_data`: additional data individual for each type
* `decorators`: the [decorators](https://github.com/DaFuqs/StarrySky/wiki/Adding-Decorators) this sphere can generate with, in an `id : chance` format. This can be plants, a water pond, or in this case a 30 % chance for cactus, 30 % chance for dead bushes and a chance of 10 % to have an X on it with a creasure chest inside
* `spawns`: the entities that can spawn on this sphere

# Sphere Types