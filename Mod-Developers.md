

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
```

