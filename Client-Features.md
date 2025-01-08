## ToadClientUtils
Custom utility class for client.

Methods for quickly creating buttons, for extending tooltips, getting component styles by mouse position, and creating layers for entities.

Example custom layers:
```java 
    public static final ModelLayerLocation EX = register("ex");
    public static final ModelLayerLocation EX1 = register("ex", "1");

    public static ModelLayerLocation register(String name) {
        return ToadClientUtils.addMain(ExampleMod.MODID, name); //Main register
    }

    public static ModelLayerLocation register(String name, String layer) {
        return ToadClientUtils.register(ExampleMod.MODID, name); // 'layer' register
    }
```

Get component and aplying to `handleComponentClicked` in `Screen`:
```java
@Override
protected boolean clickAtComponent(double mx, double my, int button) {
     return ToadClientUtils.getCentredStyleOf(this.font, TEXT, mx, my, 2, 15).map(this::handleComponentClicked).orElse(false);
}
```

## GLU & ToadlyMemoryTracker
ToadlyMemoryTracker - Custom RAM tracker based on vanilla. Allows you to allocate memory, free memory and more.
```java
public void bufferOperations() {
    this.byteBuf = ToadlyMemoryTracker.byteAlloc(8); //Allocate
    this.intBuf = ToadlyMemoryTracker.intAlloc(8); //Allocate
    LOGGER.info("Buf: '{}'", this.intBuf.get()); //Some operations
    this.intBuf = ToadlyMemoryTracker.intResize(this.intBuf, 10); //Re-size
    LOGGER.info("Buf: '{}'", this.intBuf.get()); //Some operations
    ToadlyMemoryTracker.memFree(this.intBuf); // Free memory
}
```

GLU - vanilla-style wrapper for some GL methods.

```java
public void close() {
    GLU.unbindBuffer(this.mainTarget); //Unbind
    GLU.deleteBuffers(this.buffers); //Delete
}
```
## Graphics2D
A small set of utilities for rendering in screen.

```java
public void render(GuiGraphics graphics) {
    Graphics2D.point(graphics, 20, 60);
    Graphics2D.fill(graphics, 10, 10 /*10 + 10 : x + 10*/, 10, 10, 0); //Automatic addition of X and Y to W and H
    Graphics2D.scissor(graphics, 90, 90, 40, 40, () -> Graphics2D.point(graphics, 35, 35));
}
```

