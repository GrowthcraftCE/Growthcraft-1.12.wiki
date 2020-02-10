This page includes how-to's for extending Growthcraft. 

## Growthcraft Rope Fence
Growthcraft Ropes can be attached to any vanilla or Growthcraft fence. If you want to extend this to your mod, you will need to do the following. 

1. Create a block class that extends growthcraft.core.common.block.BlockRopeKnot

```
public class BlockAppleFenceRopeKnot extends BlockRopeKnot {
    public BlockAppleFenceRopeKnot(String unlocalizedName, Block baseFence) {
        super(unlocalizedName, baseFence, Reference.MODID);
    }
}
```

*_Note, the following can vary depending on the structure of your mod._*

2. Define your block in your mod class and instantiate it.

```
public class GrowthcraftApples {
  BlockAppleFenceRopeKnot ropeKnotApple;

  @Mod.EventHandler
  public static void preInit(FMLPreInitializationEvent event) {
    ropeKnotApple = new BlockAppleFenceRopeKnot("rope_knot_apple", GrowthcraftApplesBlocks.blockAppleFence.getBlock());
  }

  @Mod.EventHandler
  public static void postInit(FMLPostInitializationEvent event) {  
    OreDictionary.registerOre("ropeKnotFence", ropeKnotApple.getBlock());
  }

  @SubscribeEvent
  public void registerBlocks(RegistryEvent.Register<Block> event) {
    ropeKnotApple.registerBlock(registry);
  }

  // We have to register it as an item in order for the ore dictionary to work.
  @SubscribeEvent
  public void registerItems(RegistryEvent.Register<Item> event) {
    ropeKnotApple.registerBlockItem(registry);
  }
```

3. Setup your blockstate asset resource.



 
