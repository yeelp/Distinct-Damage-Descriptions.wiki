This section is for modders who want to write compatibility with DDD, or an addon for DDD, or well, anything else really that requires Java and DDD!

# Setting Up DDD
Getting DDD working in your project is the same as what you would do if you wanted to contribute to DDD directly; you add it as a dependency. You can follow [the same steps outlined in the README](https://github.com/yeelp/Distinct-Damage-Descriptions?tab=readme-ov-file#adding-distinct-damage-descriptions-as-a-dependency) to add DDD as a dependency using the CurseMaven plugin.

# What can I access with DDD?
Pretty much everything is accessible if you're working with DDD using Java since you have the whole project as a dependency. But here's a collection of things a modder is most likely to interact with: DDD's API, Events and Registries.

## API
DDD's API is primarily how you access all of DDD's [capabilities](#The-Different-Capabilities). DDD's API is broken down into two components: and [Accessor](#ddds-accessor) and a [Mutator](#ddds-mutator). The Accessor is the primary part you'd use; that's the one that has all the methods to access capabilities. The Mutator is used for registering custom capabilities.

DDD's API is accessed through its `DDDAPI` class, located in the `yeelp.distinctdamagedescriptions.api` package. The API is initialized during pre init. You then select which part of the API you're using. For example, accessing an IDamageDistribution using the API would look like
```java
DDDAPI.accessor.getDamageDistribution(thing);
```

### Accessing and Creating Capabilities

#### DDD's Accessor
DDD's Accessor API is how you get access to the different capabilities. But note that not everything has every capability. For example, only shields will have a ShieldDistribution. Thus, API calls typically return their result wrapped in Java's [`Optional`](https://www.google.com/url?sa=t&source=web&rct=j&opi=89978449&url=https://docs.oracle.com/javase/8/docs/api/java/util/Optional.html&ved=2ahUKEwiOjaSaz6uQAxW-LtAFHVgnIzwQFnoECBkQAQ&usg=AOvVaw1NsIVpcjFo51KxWnBISjT4) for convenience to avoid having an `if null` style check every time you make an API call. Instead, you can make a call like:

```java
DDDAPI.accessor.getDamageDistribution(thing).ifPresent(...);
```

`Optional::ifPresent` takes a [`Consumer`](https://www.google.com/url?sa=t&source=web&rct=j&opi=89978449&url=https://docs.oracle.com/javase/8/docs/api/java/util/function/Consumer.html&ved=2ahUKEwiUk-OK4cyQAxU138kDHVZ8CEIQFnoECCMQAQ&usg=AOvVaw3goNzP4bI_yR7mgAFREx-h) that acts upon the result *but only if it exists*, so you can avoid if statements that check if the result is null. If you aren't familiar with functional programming in Java, you'd set it up like this:

```java
DDDAPI.accessor.getDamageDistribution(thing).ifPresent((distribution) -> {
    //distribution will be the IDamageDistribution and will always be nonnull since this is only executed if it is present
});
```

Of course there's a bunch of other ways to use Java Optionals, so read the documentation if you're unfamiliar with it. DDD's API calls make heavy use of Optionals.

Alternatively, if you know ***for sure*** that something has a damage distribution, you can use `getDamageDistributionUnsafe` instead. This is *only* available for API calls that retrieve an `IDamageDistribution`. This API call **will not return null** if the capability isn't present, it will instead **throw an unchecked `NoSuchElementException`** since the `getDamageDistributionUnsafe` call just does a `getDamageDistribution` call and does an `Optional::get` on the result. The one thing the unsafe version does is check if the input argument is null first and throws a `NullPointerException` if it is. The "safe" versions of these calls allow null inputs. A null input is treated the same as an input that doesn't have the capability; in both instances, you get an Optional with a default capability, be it a default damage distribution, default shield distribution, etc. You get these results even if default distributions are disabled in the config. You can always check if a distribution is default or not with a simple `instanceof IDefaultDistribution`. Typically, you won't need this check since you'll want to operate on whatever distribution you get and default distributions work normally but throw `UnsupportedOperationException` on any kind of modification methods.

#### DDD's Mutator
DDD's Mutator API is for registering custom capabilities. This would be for creating and registering your own implementations of `IDistribution` or `IDamageResistances` in instances where you want to create a DDD capability that is more dynamic than the usual capabilities. Capabilities can be updated with modifiers, but only in specific static ways. If you need dynamic updating of a capability, such as the way DDD's Tinker's Construct integration works, use DDD's Mutator API to register it. You will also need to register a capability distributor and register it in `DDDCapabilityDistributors`. That class has 3 methods that are relevant:

- `addItemCap`: For adding capabilities that attach to items.
- `addProjCap`: For adding capabilities that attach to projectiles.
- `addMobCap`: For adding capabilities that attach to entities.

All methods take the capability distributor as the argument. You can write a capability distributor by extending [`AbstractCapabilityDistributor`](https://github.com/yeelp/Distinct-Damage-Descriptions/blob/master/src/main/java/yeelp/distinctdamagedescriptions/capability/distributors/AbstractCapabilityDistributor.java). This class is parameterized by 3 parameters: the type of things that get the capability, the type of configuration for the capability and the type of capability. You can see examples [here](https://github.com/yeelp/Distinct-Damage-Descriptions/tree/master/src/main/java/yeelp/distinctdamagedescriptions/capability/distributors) (Look at the DamageDistribution, MobResistances, ArmorDistribution and ShieldDistribution distributors).

Note that DDD first applies modded capabilities before applying base capabilities. If an item gets an `IDamageDistribution` from some distributor, it won't get the base `DamageDistribution` implementation. The takeaway here is that your capability distributor just needs to isolate the items (or mobs or projectiles) it wants to attach to. DDD will attach your capability to the appropriate things first and you don't need to worry about anything else. All of that isolating stuff is done in the `isApplicable` method.

To illustrate, look at DDD's Tinker's Construct integration. For tools, DDD uses its own [`TinkerDamageDistribution`](https://github.com/yeelp/Distinct-Damage-Descriptions/blob/master/src/main/java/yeelp/distinctdamagedescriptions/integration/tic/tinkers/capability/TinkerDamageDistribution.java) which it applies to the tools. This Damage Distribution updates depending on the head pieces of the tool. Part of the way this distribution works is shared with Tetra integration, so it extends a subclass of `ModUpdatingDamageDistribution` (more on that in a bit). At the end, the capability has a on register callback where it uses DDD's Mutator API to register the capability for items and for projectiles. It also registers a capability distributor elsewhere that is parameterized with `ItemStack, IDamageDistribution, IDamageDistribution`. The `isApplicableMethod` checks that whatever item stack we apply to has to extends Tinker's Construct's `TinkerToolCore`. Nothing else will get this capability.

If you're writing a custom `IDamageDistribution`, you may wish to consider extending [`ModUpdatingDamageDistribution`](https://github.com/yeelp/Distinct-Damage-Descriptions/blob/master/src/main/java/yeelp/distinctdamagedescriptions/integration/capability/ModUpdatingDamageDistribution.java), which has most of the framework already implemented. You just need to write implementations for the overloaded `getUpdatedWeights` method, where you should return the updated weights *if* they are different. If they are the same or no changes are to be made to the weights of the distribution, return an empty `Optional`. You should return empty Optionals for the overloaded versions of the method that take capability providers you aren't using; e.g. if your capability is only being attached to items, return an empty Optional for the overloaded `getUpdatedWeights` that take an `EntityLivingBase` or `IProjectile`.

### The Different Capabilities
The following sections describe the different capabilities DDD has and what can be done with them. They are all found in `yeelp.distinctdamagedescriptions.capability`.

#### IDistribution
`IDistribution` is the root capability for `IDamageDistribution`, `IArmorDistribution` and `ShieldDistribution`. All those capabilities extend this.

An important thing to note is the difference between certain methods. Each method like `getWeight` has a version called `getBaseWeight`. The "base" version gets the base weights *before* any modifiers.

##### IDamageDistribution
`IDamageDistribution` is what items, mobs and projectiles use to determine what damage they do.

When retrieved through DDD's API, an `IDamageDistribution` will call its `update` method. This method is overloaded for `ItemStack`, `EntityLivingBase` and `IProjectile` arguments and allows the distribution to update based on whatever conditions you want. Distributions attached to items only call the `ItemStack` version, mobs call only the `EntityLivingBase` version and projectiles only call the `IProjectile` version. Calling `update` deliberately while not passing in whatever the distribution is attached to may lead to undefined behaviour! The base implementation of these methods checks if any [modifiers](#modifiers) should be applied. Custom versions, like the damage distributions applied to Tinker's Construct tools or Lycanites Mobs equipment will update their damage distributions based on properties of the item itself in the `update` method, then pass the call to the parent's `update` to check for modifiers.

The `IDamageDistribution` has a method that distributes damage into different types based on this distribution's weights. It returns a `DamageMap`; a map that maps damage types to the amount of damage inflicted of that type. `DamageMap` is really just `Map<DDDDamageType, Float>` under the hood. Having it as its own type cleans up code and makes it more readable.

If you have the whole of DDD in your workspace, please note that First Aid (which DDD integrates with) has it's own `IDamageDistribution`. Make sure you're using DDD's `IDamageDistribution`, found in `yeelp.distinctdamagedescriptions.capability.IDamageDistribution`.

##### IArmorDistribution
`IArmorDistribution` is what DDD attaches to armor for the armor to determine how effective it is against certain types. It basically has the same methods as the damage distributions, the only notable difference is its `distributeArmor` method, which differs from the `IDamageDistribution` `distributeDamage` method. The `distributeArmor` method distributes to an `ArmorMap`; a map that maps damage types to (armor, toughness) tuples. It uses a container class for armor called `ArmorValues`. `ArmorValues` implement `Comparable` and `Iterable`. Comparing armor values compares armor first and then toughness; so if two armor tuples have the same armor values, the one with the higher toughness will be considered "bigger". Iterating over `ArmorValues` will iterate over the tuple's armor values first, and then its toughness value. The `ArmorMap` itself is a `Map<DDDDamageType, ArmorValues>`.  

##### ShieldDistribution
`ShieldDistribution` is just a special implementation of `IDistribution`. It has a special `block` method that reduces a `DamageMap`'s damage based on the weights of this `ShieldDistribution`. The `block` method returns the same `DamageMap` you pass in and **it does modify that map**. It only returns the `DamageMap` to chain calls together more easily.

To illustrate, the two following code snippets are functionally identical.
```java
ItemStack shield = getShieldFromSomewhere();
DamageMap map = getSomeDamageMap();
DDDAPI.accessor.getShieldDistribution(shield).ifPresent((dist) -> {
    dist.block(map).forEach(...);
});
```

```java
ItemStack shield = getShieldFromSomewhere();
DDDAPI.accessor.getShieldDistribution(shield).ifPresent((dist) -> {
    DamageMap map = getSomeDamageMap();
    dist.block(map);
    map.forEach(...);
});
```
#### IDamageResistances
The base of all the mob resistances capabilities. This base version doesn't have anything about adaptability. The extended [`IMobResistances`](#IMobResistances) has all the information about adaptability. This root capability only store resistances and immunities. Just like `IDistribution`, each method has a "base" version that gets the resistance or immunity *before* any modifiers are applied. It also updates when retrieved through the API and the base implementation checks for modifiers that should apply or not.

##### IMobResistances
When dealing with resistances, this is the interface you will usually be dealing with. This has the additional functionality of mob adaptability. Much like resistances, this has separate methods for getting if a mob was originally adaptive, or getting their base and current adaptability amount.

#### IMobCreatureType
Used mainly in CraftTweaker scripts, creature types can group certain mobs together and give them certain properties. On its own, it can grant an immunity to being set on fire, immunity to certain potions effects, and immunity to critical hits.

#### IDDDCombatTracker
This is where the individual combat calculations are done that are entity specific. Combat calculations are shared with [`DDDCombatCalculations`](https://github.com/yeelp/Distinct-Damage-Descriptions/blob/master/src/main/java/yeelp/distinctdamagedescriptions/util/lib/damagecalculation/DDDCombatCalculations.java) which serves as an event handler to listing to `LivingAttack`, `LivingHurt` and `LivingDamage` events, pass specific info to the combat tracker and then operate on what the tracker does afterwards. Unless you're drastically trying to alter how DDD does calculations or are trying to simulate combat in an unusual way, you probably aren't going to need this.

### DDDDamageType
Stored in the `api` package since it is a way to interact with DDD. Typically, you'll be getting specific damage types through the [registries](#registries). You usually won't need to do anything specific with a `DDDDamageType`, it stores information about formatting, death messages and if it is a custom registered type (like through CraftTweaker). You can hide or unhide types so they don't show up on tooltips here. Types also store if they are physical or special here. This category isn't used that much with DDD but it is an option. In particular, DDD only uses it to display physical types (which by default are slashing, piercing and bludgeoning) first in tooltips.

### DDDPredefinedDistribution

### IDDDCapModifier

## Events

## Configurations

### Projectile Configurations

## Registries

### Damage Types

### Damage Distributions

### Creature Types

### Modifiers

### Other Registries

#### Trackers

#### Potions

