

## Rope Fences

### Register your block.

```
public static final RegistryObject<GrowthcraftRopeFenceBlock> bambooPlankFenceRopeLinen;

static {
  bambooPlankFenceRopeLinen = BLOCKS.register(
    UnlocalizedName.BAMBOO_PLANK_FENCE_ROPE_LINEN,
    () -> new GrowthcraftRopeFenceBlock(bambooPlankFence.get())
  );
}

// Be sure to exclude your block from the item registry.
```

### Add your rope fence block to the appropriate tags.
```
data/growthcraft/tags/blocks/rope_fence.json
data/minecraft/tags/blocks/wooden_fences.json
```

### Add the blockstate and models

The default model is the center fence post with the rope tied around it. If it is connected to a rope block, then the sided property will equal one. If it is connected to a fence, the sided property will equal two.

```
assets/growthcraft_bamboo/blockstates/bamboo_plank_fence_rope_linen.json
{
  "multipart": [
    {
      "apply": {
        "model": "growthcraft_bamboo:block/bamboo_plank_fence_rope_linen"
      }
    },
    {
      "when": {
        "north": 1
      },
      "apply": {
        "model": "growthcraft:block/rope_linen_side",
        "uvlock": false
      }
    },
    {
      "when": {
        "north": 2
      },
      "apply": {
        "model": "growthcraft_bamboo:block/bamboo_plank_fence_side",
        "uvlock": true
      }
    },
    {
      "when": {
        "east": 1
      },
      "apply": {
        "model": "growthcraft:block/rope_linen_side",
        "y": 90,
        "uvlock": false
      }
    },
    {
      "when": {
        "east": 2
      },
      "apply": {
        "model": "growthcraft_bamboo:block/bamboo_plank_fence_side",
        "y": 90,
        "uvlock": true
      }
    },
    {
      "when": {
        "south": 1
      },
      "apply": {
        "model": "growthcraft:block/rope_linen_side",
        "y": 180,
        "uvlock": false
      }
    },
    {
      "when": {
        "south": 2
      },
      "apply": {
        "model": "growthcraft_bamboo:block/bamboo_plank_fence_side",
        "y": 180,
        "uvlock": true
      }
    },
    {
      "when": { "west": 1 },
      "apply": { "model": "growthcraft:block/rope_linen_side", "y": 270, "uvlock": false }
    },
    {
      "when": { "west": 2 },
      "apply": { "model": "growthcraft_bamboo:block/bamboo_plank_fence_side", "y": 270, "uvlock": true }
    }
  ]
}
```
```
assets/growthcraft_bamboo/models/bamboo_plank_fence_rope_linen.json
{
  "textures": {
    "0": "growthcraft:block/rope_knot",
    "1": "growthcraft_bamboo:block/bamboo_plank",
    "particle": "growthcraft:block/rope_knot"
  },
  "elements": [
    {
      "name": "fence_post",
      "from": [ 6.0, 0.0, 6.0 ],
      "to":   [ 10.0, 16.0, 10.0 ],
      "faces": {
        "north": { "texture": "#1", "uv": [ 0.0, 0.0, 4.0, 16.0 ] },
        "east": { "texture": "#1", "uv": [ 0.0, 0.0, 4.0, 16.0 ] },
        "south": { "texture": "#1", "uv": [ 0.0, 0.0, 4.0, 16.0 ] },
        "west": { "texture": "#1", "uv": [ 0.0, 0.0, 4.0, 16.0 ] },
        "up": { "texture": "#1", "uv": [ 0.0, 0.0, 4.0, 4.0 ] },
        "down": { "texture": "#1", "uv": [ 0.0, 0.0, 4.0, 4.0 ] }
      }
    },
    {
      "name": "South",
      "from": [ 5.0, 6.0, 10.0 ],
      "to": [ 11.0, 14.0, 11.0 ],
      "faces": {
        "north": { "texture": "#0", "uv": [ 0.0, 0.0, 6.0, 8.0 ] },
        "east": { "texture": "#0", "uv": [ 0.0, 0.0, 1.0, 8.0 ] },
        "south": { "texture": "#0", "uv": [ 0.0, 0.0, 6.0, 8.0 ] },
        "west": { "texture": "#0", "uv": [ 0.0, 0.0, 1.0, 8.0 ] },
        "up": { "texture": "#0", "uv": [ 0.0, 0.0, 6.0, 1.0 ] },
        "down": { "texture": "#0", "uv": [ 0.0, 0.0, 6.0, 1.0 ] }
      }
    },
    {
      "name": "North",
      "from": [ 5.0, 6.0, 5.0 ],
      "to": [ 11.0, 14.0, 6.0 ],
      "faces": {
        "north": { "texture": "#0", "uv": [ 0.0, 0.0, 6.0, 8.0 ] },
        "east": { "texture": "#0", "uv": [ 0.0, 0.0, 1.0, 8.0 ] },
        "south": { "texture": "#0", "uv": [ 0.0, 0.0, 6.0, 8.0 ] },
        "west": { "texture": "#0", "uv": [ 0.0, 0.0, 1.0, 8.0 ] },
        "up": { "texture": "#0", "uv": [ 0.0, 0.0, 6.0, 1.0 ] },
        "down": { "texture": "#0", "uv": [ 0.0, 0.0, 6.0, 1.0 ] }
      }
    },
    {
      "name": "West",
      "from": [ 5.0, 6.0, 6.0 ],
      "to": [ 6.0, 14.0, 10.0 ],
      "faces": {
        "north": { "texture": "#0", "uv": [ 0.0, 0.0, 1.0, 8.0 ] },
        "east": { "texture": "#0", "uv": [ 0.0, 0.0, 6.0, 8.0 ] },
        "south": { "texture": "#0", "uv": [ 0.0, 0.0, 1.0, 8.0 ] },
        "west": { "texture": "#0", "uv": [ 0.0, 0.0, 6.0, 8.0 ] },
        "up": { "texture": "#0", "uv": [ 0.0, 0.0, 1.0, 6.0 ] },
        "down": { "texture": "#0", "uv": [ 0.0, 0.0, 1.0, 6.0 ] }
      }
    },
    {
      "name": "East",
      "from": [ 10.0, 6.0, 6.0 ],
      "to": [ 11.0, 14.0, 10.0 ],
      "faces": {
        "north": { "texture": "#0", "uv": [ 0.0, 0.0, 1.0, 8.0 ] },
        "east": { "texture": "#0", "uv": [ 0.0, 0.0, 6.0, 8.0 ] },
        "south": { "texture": "#0", "uv": [ 0.0, 0.0, 1.0, 8.0 ] },
        "west": { "texture": "#0", "uv": [ 0.0, 0.0, 6.0, 8.0 ] },
        "up": { "texture": "#0", "uv": [ 0.0, 0.0, 1.0, 6.0 ] },
        "down": { "texture": "#0", "uv": [ 0.0, 0.0, 1.0, 6.0 ] }
      }
    }
  ]
}
```