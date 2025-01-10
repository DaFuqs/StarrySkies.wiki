Starry Skies adds new advancement criteria - meaning requirements that you  can specify in your advancements as "player must have done that to unlock this advancement".

You can find general documentation about how to create advancements [in the Minecraft wiki](https://minecraft.wiki/w/Advancement_definition)

## Spheroid Discovered: "sphere_discovered"
Every few seconds Starry Skies runs a check if the player is close to one of Starry's spheres. The closest sphere is matched against this advancement criterion.

### Properties
* `ids`:  A list of sphere identifiers. If the player is close to any one of these the criterion returns true. If the list is empty it will return true if the player is close to any sphere.

### Example
```
"criteria": {
  "my_sphere_discovered": {
    "trigger": "starry_skies:sphere_discovered",
    "conditions": {
      "ids": [
        "starry_skies:overworld/decorative/glass/glass",
        "starry_skies:overworld/essential/glowstone"
      ]
    }
  }
}
```
