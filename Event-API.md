# Creating Events
In order to create an event, you should create a new class that extends ```com.github.kevindagame.voxelsniper.events.Event``` or any of it's subclasses. <br>
When an event is cancellable, it should also implement ```com.github.kevindagame.voxelsniper.events.Cancellable```.<br>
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
In order to listen for events, we need to register a listener on the _HandlerList _of the event:
```java
PlayerSnipeEvent.getHandlerList().registerListener(EventPriority.HIGH, (ev) -> {
	// do stuff
});
```
The _EventPriority_ could be _HIGH_, _MEDIUM_ or _LOW_. Listeners with a low priority will be called first, followed by the Listeners with a medium priority. Listeners with a high priority will be called last. This is especially useful if an event can be altered by listeners (for example if an event is cancellable). This way, you could ensure a logging listener is always called when last. <br>
cancellable can be cancelled by calling ```event.setCancelled(true)```. <br>
The _EventPriority_ coulld also be omitted entirely. In this case, the _EventPriority_ will default to _MEDIUM_.
```java
PlayerSnipeEvent.getHandlerList().registerListener(ev -> {
	// do stuff
});
```
Instead of an lambda, a method reference could also be used, as long as the method signature matches that of a Consumer<eventclass>. <br>
```java
public void registerEvents() {
	PlayerReplaceMaterialChangedEvent.getHandlerList().registerListener(this::handleEvent);
}

private void handleEvent(PlayerReplaceMaterialChangedEvent ev) {
	ev.getPlayer().sendMessage("Test SniperReplaceMaterialChangedEvent in function");
}
```

The example code could also be found here: [here](https://github.com/KevinDaGame/VoxelSniper-Reimagined/blob/438fbdb6a75c8053186545b3263d29ec1be7ad63/VoxelSniperCore/src/main/java/me/lennart99/test/EventManager.java)
