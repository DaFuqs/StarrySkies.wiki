You are able to create new dimensions using Starry Skies worldgen. For this we will have to:
- create 1+ Generation Groups
- create a System Generator
- create new Spheres
- create the Dimension

## Creating the System Generator

`data/<your_pack>/starry_skies/system_generator/`

```json5
{
  "spheres_per_system": 2000,
  "min_distance_between_spheres": 10,
  "floor_height": 0,
  "floor_state": {
    "Name": "minecraft:water"
  },
  "bottom_state": {
    "Name": "minecraft:bedrock"
  },
  "fixed_spheres": [
    {
      "system_x": 0,
      "system_y": 0,
      "x": 16,
      "y": 70,
      "z": 16,
      "sphere_id": "starry_skies:spawn/overworld"
    }
  ]
}
```

## Creating 1+ Generation Groups
A Generation Group is a set of spheres that share the same 'priority' to generate, so to speak.
Each time a system (a 16x16 chunk collection of spheres) is generated, each sphere generation attempt will look at the weighted list of Generation Groups in the dimension and then looks at the weighted list of Spheres in that Generation Group.

That makes sure that even if there are 1000 entries in a Generation Group called `ores` and only 2 entries in a Generation Group called `wood`, you can still be sure `wood` and `ore` spheres generate in the ratio of your choice.

`data/<your_pack>/starry_skies/generation_groups/`

```json5
{
  "system_generator": "starry_skies:overworld", // id of a System Generator
  "weight": 10 // float
}
```

## Creating new spheres

`data/<your_pack>/starry_skies/configured_sphere/`

```json5
{
  "type": "starry_skies:shell",
  "config": {
    [...]
    "generation": {
      "weight": 1.5,
      "group": "starry_skies:overworld/wood"
    }
  }
}
```

## Creating the dimension
- create a new dimension file (in `data/<your_pack>/dimension` as usual) and for the chunk
- as the chunk generator use`starry_skies:starry_skies`
  - this will pass worldgen to Starry Skies
- add the `biome_source` property as usual
  - this defines which biomes are used in the dimension
- add a property `system_generator` that points to your System Generator of your choice
  - this will give the Starry Skies chunk generator the information which spheres it should generate

## Example: The Starry End
```json5
{
  "type": "starry_skies:end",
  "generator": {
    "type": "starry_skies:starry_skies",
    "system_generator": "starry_skies:end",
    "biome_source": {
      "type": "minecraft:fixed",
      "biome": "starry_skies:end"
    }
  }
}
```