This is class contains a ModelLayer register utils

> Link : lib/api/client/ToadClientUtils 

Layer registry.

**Example**
``` 
    public static final ModelLayerLocation EX = register("ex");
    public static final ModelLayerLocation EX1 = register("ex", "1");

    public static ModelLayerLocation register(String name) {
        return ToadClientUtils.addMain(ExampleMod.MODID, name); //Main register
    }

    public static ModelLayerLocation register(String name, String layer) {
        return ToadClientUtils.register(ExampleMod.MODID, name); // 'layer' register
    }
```




