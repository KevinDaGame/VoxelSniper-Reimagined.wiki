# Creating Events
In order to create an event, you should create a new class that extends ```com.github.kevindagame.voxelsniper.events.Event``` or any of it's subclasses. <br>
Every event class should have a static final field, replacing ```classname``` with the classname of the event you are creating:
```java
private static final HandlerList<classname> handlers = new HandlerList<>();
```
This HandlerList should then be returned in the instance method _getHandlers_ and the static method _getHandlerList_, replacing ```classname``` with the classname of the Event you are creating:
```java
public static HandlerList<classname> getHandlerList() {
    return handlers;
}

@Override
protected HandlerList<classname> getHandlers() {
    return handlers;
}
```

HandlerList should be imported from ```com.github.kevindagame.voxelsniper.events```. <br>
Example event classes could be found [here](https://github.com/KevinDaGame/VoxelSniper-Reimagined/tree/feature/events/VoxelSniperCore/src/main/java/com/github/kevindagame/voxelsniper/events/player).

# Listening for Events
In order to listen for events
```java
PlayerSnipeEvent.getHandlerList().registerListener(EventPriority.HIGH, (ev) -> {
	// do stuff
});
```

Example code: [here](https://github.com/KevinDaGame/VoxelSniper-Reimagined/blob/c326e4629f1d9fcea9b05b52130e4fc53409837f/VoxelSniperCore/src/main/java/me/lennart99/test/EventManager.java)
