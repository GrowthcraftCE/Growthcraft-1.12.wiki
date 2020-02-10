This page includes how-to's for extending Growthcraft. 

## Growthcraft Rope Fence
Growthcraft Ropes can be attached to any vanilla or Growthcraft fence. If you want to extend this to your mod, you will need to do the following. 

1. Create a block class that extends growthcraft.core.common.block.BlockRopeKnot
`
public class BlockAppleFenceRopeKnot extends BlockRopeKnot {
    public BlockAppleFenceRopeKnot(String unlocalizedName, Block baseFence) {
        super(unlocalizedName, baseFence, Reference.MODID);
    }
}
`

 
