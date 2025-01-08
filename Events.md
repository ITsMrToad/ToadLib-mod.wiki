1. ChunkTickEvent.
Called every tick in the chunk, has start(before minecraft) and end(after)
```java
@SubscribeEvent
public static void onChunkTickStart(ChunkTickEvent.Start event) {
       LOGGER.info("Ticking before minecraft...");
}

@SubscribeEvent
public static void onChunkTickEnd(ChunkTickEvent.End event) {
       LOGGER.info("Ticking before minecraft...");
}

```
2.RegisterCustomSpawnersEvent
Registers net.minecraft.world.level.CustomSpawner for a particular dimension.
```java
@SubscribeEvent
public static void registerSpawners(RegisterCustomSpawners event) {
       event.register(new CustomSpawnerHolder((serverLevel, enemies, friendlies) -> {
             ToadLib.LOGGER.info("Tick as custom spawner for overworld.");
             return 0;
       }, ServerLevel.OVERWORLD));
}
```
3. RegisterImmuneEvent 
Registers immunity to a certain effect for a certain EntityType.
```java
@SubscribeEvent
public static void immuneRegister(RegisterImmuneEvent event) {
       event.register(EntityType.PLAYER, MobEffects.REGENERATION); //Now the player will not be able to get the regeneration effect.
}

//You can also “delete” immunity using the method of the same name
```
4.RegisterSavedDataEvent
See “Registering and using saved data” sidebar.
