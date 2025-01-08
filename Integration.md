Simple functional interface - ```lib/api/integration/Integration.class```.
It aims to help with compatibility with other mods.

```java
@FunctionalInterface
public interface Integration {

    String modid(); // Target modid

    default String findLocation(String s) {
        return this.modid() + ":" + s; //Get a location(/assets) from target mod
    }

    default boolean isLoaded() {
        return ModList.get().isLoaded(this.modid()); //Check if the target is loaded
    }

    //Since 1.2.0
    default Optional<ToadConfig> getConfig() {
        return ToadConfigs.byId(this.modid()); //Get toad config of target
    }
}

```

Example:
Let's say the target is H+.

```java
public static final Integration H_PLUS = () -> "h_plus";

public static void applyMobBuff(SomeBuffApplicator obj) {
   if(H_PLUS.isLoaded()) {
      obj.apply(); // Some actions
   }
}

@OnlyIn(Dist.CLIENT)
public static void applyMobBuff(SomeTextureDrawer obj) {
   if(H_PLUS.isLoaded()) {
      ResourceLocation rl = H_PLUS.findLocation("asset path");
      obj.draw(rl);
   }
}

```


