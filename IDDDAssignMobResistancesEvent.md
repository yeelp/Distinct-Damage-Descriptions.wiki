This event is fired when a mob is spawned in the world. It is only ever fired once per mob. It is even fired for players too (it will fire once for each player when they join the world for the first time, and never again), so keep that in mind. This event is designed to allow you to alter a mob's resistances permanently when they spawn to create conditional resistances such as mobs having special resistances when spawned in certain dimensions, etc.

### Importing the class
You may need to import the class to avoid any errors.
```zenscript
import mods.ddd.events.AssignMobResistancesEvent;
```

### Extending ILivingEvent
This event extends CraftTweaker's [ILivingEvent](https://docs.blamejared.com/1.12/en/Vanilla/Events/Events/ILivingEvent). So anything accessible to that event is also accessible to IAssignMobResistancesEvent.

### What can you do with this?
#### ZenGetters
|ZenGetters|Return Type|Notes|
|:---------|:----------|:----|
|resistances|[Resistances](https://github.com/yeelp/Distinct-Damage-Descriptions/wiki/Resistances)|Gets the resistances capability that will be given to the mob. The idea in using this event is to make changes to this in this event!|
|world|[IWorld](https://docs.blamejared.com/1.12/en/Vanilla/World/IWorld)|Get the world the mob is about to be spawned in. Might be safer than trying to get the world from the ILivingEntity directly.|