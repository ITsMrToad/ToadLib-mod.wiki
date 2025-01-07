With ToadLib you can register SavedData without the use of mixins.

1. Create a SavedData class:
```java
@MethodsReturnNonnullByDefault
public class CustomSavedData extends SavedData {

    public int data = 0;
    private final ServerLevel serverLevel;

    public CustomSavedData(ServerLevel serverLevel) {
        this.serverLevel = serverLevel;
    }

    //Cool tick method
    public void tick() {
        this.serverLevel.rainLevel = this.data;
    }

    @Override
    public CompoundTag save(CompoundTag nbt) {
        nbt.putInt("Data", this.data); //Save our 'Data'
        return nbt;
    }
}
```
2. Registration:
```java
public static final LoadableSavedData<CustomSavedData> LOADER = (serverLevel, nbt) -> {
     CustomSavedData data = new CustomSavedData(serverLevel);
     data.data = nbt.getInt("Data"); // Load our 'Data'
     return data;
};

//Register new SavedData
@SubscribeEvent
public static void registerSavedData(RegisterSavedDataEvent event) {
     event.register(LOADER, CustomSavedData::new, "some_file"); //Replace 'some_file' with you file name
}
```
3. You can now use your CustomSavedData:
```java
@Mod.EventBusSubscriber(modid = MODID)
public class CoolMod {

    public static Optional<Supplier<CustomSavedData>> getInstance() {
        return ToadLib.findSavedData("some_file"); //Get CustomSavedData by file name. Don't invoke before server level initializing!
    }

    @SubscribeEvent //Saved data usage example
    public static void coolTickListener(TickEvent.LevelTickEvent event) {
        getInstance().map(Supplier::get).ifPresent(data -> {
            if (data.data == 0) {
                data.tick();
                ToadLib.LOGGER.info("Tick!");
            } else {
                ToadLib.LOGGER.info("Data is '{}'", data);
            }
        });
    }
}
```

