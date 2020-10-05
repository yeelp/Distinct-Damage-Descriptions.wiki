# CraftTweaker Integration
As of Distinct Damage Descriptions 1.1.0-beta, you can now access certain features from Distinct Damage Descriptions using CraftTweaker.

`IEntityLivingBase` has been extended. You can now access an entity's creature type using the `creatureType` getter. You can then get main and sub types using `mainType` and `subType` getters. You can also get the entity's modifier for certain damage types using the ZenMethod `getModifierForDamageType(String)`. Keep in mind custom damage types are prefixed with 'ddd_' as in 'ddd_example'.


You can access Distinct Damage Descriptions custom events using CraftTweaker as well! You can import the ZenClass `mods.ddd.events.DDDEvents` to access them. There are two events you can listen to. Both events extend the base `CTDDDEvent`, which extends `IEntityEvent`, which has the following fields:
- `IEntityLivingBase defender`: Gets the defending entity.
   - Only has a ZenGetter
- `IEntity attacker`: Gets the attacking entity. Syntactic sugar for the parent `IEntityEvent`'s `getEntity()`.
   - Only has a ZenGetter
- `float damage`: Get the total damage inflicted, after all other mods subscribed to this event have modified damage.
   - Has both a ZenGetter and ZenSetter
- `float resistance`: Get the resistance this mob has to this damage.
   - Has both a ZenGetter and ZenSetter. ZenSetter only modifies the resistance for this damage calculation only.

The two events you can listen to are:

- `onPhysicalDamage(IEventHandler<CTPhysicalDamageEvent>)`
   - Fired when physical damage is inflicted (slashing, piercing, bludgeoning)
      - `String damageType`: gets the damage type. Will be 'slashing', 'piercing' or 'bludgeoning'.

- `onCustomDamage(IEventHandler<CTCustomDamageEvent>)`
   - fired when custom damage is inflicted.
      - `List<String> damageTypes`: an Iterable of all the damage types inflicted.

### Some Examples
Here, we'll print the damage type to `crafttweaker.log`, then we'll double the damage if it's slashing damage.
```
mods.ddd.events.DDDEvents.onPhysicalDamage(function(event as mods.ddd.events.PhysicalDamageEvent)
{
	print(event.damageType);
	if(event.damageType == "slashing")
	{
		event.damage *= 2;
	}
});
```

Here, we check an `IEntityLivingBase`'s creature type when it spawns. Remember that an entity must have a main type to have a sub type.
- If the entity has 'example' as a main type, it spawns with a regeneration potion effect.
- If the entity has 'example' as a sub type, it spawns with a speed potion effect.
```
events.onSpecialSpawn(function(event as crafttweaker.event.EntityLivingExtendedSpawnEvent)
{
	if(event.entityLivingBase.creatureType.mainType == "example")
	{
		event.entityLivingBase.addPotionEffect(<potion:minecraft:regeneration>.makePotionEffect(99999, 0));
	}
	else if(event.entityLivingBase.creatureType.subType == "example")
	{
		event.entityLivingBase.addPotionEffect(<potion:minecraft:speed>.makePotionEffect(99999, 0));
	}
});
```