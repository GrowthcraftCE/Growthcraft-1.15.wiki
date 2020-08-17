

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
