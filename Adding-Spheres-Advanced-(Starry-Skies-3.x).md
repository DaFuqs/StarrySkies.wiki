Mastered the way of [adding Spheres](https://github.com/DaFuqs/StarrySkies/wiki/Adding-Spheres-(Starry-Skies-3.x)) and are in for more? Or wonder how these rainbow Spheres are made?

*Let me tell you a secret.*

## StarryStateProviders
All entries in the chapter [adding Spheres](https://github.com/DaFuqs/StarrySkies/wiki/Adding-Spheres-(Starry-Skies-3.x)) that mentioned a `BlockStateProvider` arent BlockStateProviders at all! Well, close to, but still a tad different. Unlike BlockStateProviders, these entries support the flag `reroll_for_every_pos`, which defaults to `false`.

**But what does setting that flag to true?**

Well, let's look at an existing sphere before:
```json
{
  "type": "starry_skies:core",
  "config": {
    "main_block": {
      "type": "minecraft:weighted_state_provider",
      "entries": [
        {
          "weight": 10,
          "data": {
            "Name": "minecraft:infested_deepslate"
          }
        },
        {
          "weight": 5,
          "data": {
            "Name": "minecraft:deepslate"
          }
        },
        {
          "weight": 2,
          "data": {
            "Name": "minecraft:cobbled_deepslate"
          }
        }
      ]
    },
    "core_block": {
      "type": "minecraft:simple_state_provider",
      "state": {
        "Name": "minecraft:deepslate_emerald_ore"
      }
    },
    [...]
  }
}
```

This Emerald sphere has a `weighted_state_provider` for its shell: it generates with Infested Deepslate most of the time, but also has a chance of generating with Deepslate or Cobbled Deepslate shell. Each time an Emerald sphere generates, it chooses one of these blocks.

Adding `"reroll_for_every_pos": true` will make the sphere evaluate that state provider for every block instead for every sphere instead - in this case picking an weighted entry in that list, giving the sphere a speckled shell instead.

```json5
{
  "type": "starry_skies:core",
  "config": {
    "main_block": {
      "type": "minecraft:weighted_state_provider",
      "reroll_for_every_pos": true, // <-- Where the magic happens
      "entries": [...]
```

## New State Proviers
In addition to vanilla's StateProviders, Starry Skies adds a few new ones:
- `starry_skies:weighted_block_group_state_provider`
- `starry_skies:unique_block_group_state_provider`
- `starry_skies:alternating_state_provider`

### Alternating State Provider
Takes a list of block states and alternates through them one after another. That's how the rainbow Spheres are made!

#### Properties
- `states`: A list of block states

#### Example
```json
{
  "type": "starry_skies:simple",
  "config": {
    "block": {
      "type": "starry_skies:alternating_state_provider",
      "reroll_for_every_pos": true,
      "states": [
        {
          "Name": "minecraft:white_wool"
        },
        {
          "Name": "minecraft:light_gray_wool"
        },
        {
          "Name": "minecraft:gray_wool"
        },
        [...]
```

### Weighted Block Groups
Kind of similar to a `minecraft:weighted_state_provider`, but instead of a list of block states with their weight, this one takes a `group` property.
Instead of you having to copy&paste a `minecraft:weighted_state_provider` for all your spheres, a `spectrum:weighted_block_group_state_provider` pulls the weights from [predefined lists](https://github.com/DaFuqs/StarrySkies/tree/3.0.0-1.21.4/src/main/resources/data/starry_skies/starry_skies/weighted_block_group).

```json
{
  "type": "starry_skies:simple",
  "config": {
    "reroll_for_every_pos": true,
    "block": {
      "type": "starry_skies:weighted_block_group_state_provider",
      "group": "stones"
    },
    [...]
```

That means if you want to add a new "stone" type block that is referenced all across Starry, you'll just have to add it to the `stones` weighted block group with a file in `/data/<your_pack>/starry_skies/weighted_block_group/` and you are set!

```json
{
  "group": "deepslates",
  "blocks": {
    "minecraft:deepslate": 5.0,
    "minecraft:cobbled_deepslate": 1.0,
    "minecraft:infested_deepslate": 0.5
  }
}
```

### Unique Block Groups
A StateProvider that pulls the first valid entry from a list of blocks. "Dafuq, why is that even useful", you say? Mods.
The [predefined lists](https://github.com/DaFuqs/StarrySkies/tree/3.0.0-1.21.4/src/main/resources/data/starry_skies/starry_skies/unique_block_group) feature lists of ores for quite a few mods. A `starry_skies:unique_block_group_state_provider` will grab the first one for the set of mods you have installed and uses that for all the spheres. 

```json
{
  "type": "starry_skies:simple",
  "config": {
    "reroll_for_every_pos": true,
    "block": {
      "type": "starry_skies:unique_block_group_state_provider",
      "group": "stones"
    },
    [...]
```

Want to use another base mod instead? Override the unique block group with a file in `/data/<your_pack>/starry_skies/unique_block_group/` and you are set!

```json
{
  "group": "deepslates",
  "blocks": [
    "techreborn:bauxite_ore",
    "modern_industrialization:bauxite_ore"
  ]
}

```
