# Creating tags.
> Link : /lib/api/util/ToadTagUtils.class

ToadTagUtils сontains methods for creating all existing tags.

Examples:
- For Block
```java
public static final TagKey<Block> ABSTRACT_BLOCK_TAG = create("abstract_block_tag")

public static TagKey<Block> create(String path) {
    return ToadTagUtils.createBlock(YourModMain.MODID, path)
}
```
- For EntityType<?>
```java
public static final TagKey<EntityType<?>> ABSTRACT_MOB_TAG = create("abstract_mob_tag")

public static TagKey<EntityType<?>> create(String path) {
    return ToadTagUtils.createEntityType(YourModMain.MODID, path)
}
```
