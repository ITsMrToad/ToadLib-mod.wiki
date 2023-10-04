# ToadClientUtils
This is class contains a ModelLayer register utils

> Link : lib/api/client/ToadClientUtils 

**Example**
``` 
    public static final ModelLayerLocation EX = register("ex");

    public static ModelLayerLocation register(String name) {
        return ToadClientUtils.addMain(ExampleMod.MODID, name);
    }
```

Add new layer

***

**Abstractions**

1. AbstractIVModel, Link : lib/api/client/AbstractIVModel





