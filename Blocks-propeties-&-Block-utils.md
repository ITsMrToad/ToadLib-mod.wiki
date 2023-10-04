
BlockPropertyValues — class containing a common Property values for blocks

BlockUtils — class containig a utilities for blocks

# BlockPropetyValues

> Link : `/lib/api/utils/values/BlockPropetyValues.class`

**Example**                                                                                                               

```                                                                                                                       
public static final RegistryObject<RotatedPillarBlock> EX = BLOCKS.register("ex", () -> new RotatedPillarBlock(BlockPropertyValues.plant()));
``` 
`BlockPropertyValues.plant()` — method in BlockPropetyValues [see: `BlockPropetyValues.class`]

*** 

# BlockUtils

> Link : `/lib/api/util/ToadBlockUtils.class`

### 1: `void registerFlammables(Block block, int spread, int flammability)` - Add flammable for block 

* Arguments 
* 1: `Block block` block which should flammable 
* 2: `int spread` chance to 'catch' fire from outher block
* 3: `int flammability` chance of block destruction (burning)

Example : `ToadBlockUtils.registerFlammables(Blocks.ACACIA_PLANKS, 5, 20);`

### 2: `void registerCompostables(ItemLike item, float chance)` - Add Block/item to compostables

* Arguments 
* 1: `ItemLike item` block/item which should compost
* 2: `float chance` chance fills the composter (1 lvl at a time) 

**Example** : `ToadBlockUtils.registerCompostables(Blocks.ACACIA_LEAVES, 0.3F);`

### 2: `boolean isTouchesLiquid(BlockGetter getter, BlockPos blockPos, BlockState state)` - check "block is touch liquid?"

**Example** : 
```
public class ExBlock extends Block {
  public ExBlock(Properties p) {
     super(p)
  }

  public void method1(BlockGetter getter, BlockPos pos, BlockState state) {
     if (ToadBlockUtils.isTouchesLiquid(getter, pos, state)) this.setBlock(Blocks.AIR)
  }

  //setBlock method...

}
```


