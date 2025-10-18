This section is for modders who want to write compatibility with DDD, or an addon for DDD, or well, anything else really that requires Java and DDD!

# Setting Up DDD
Getting DDD working in your project is the same as what you would do if you wanted to contribute to DDD directly; you add it as a dependency. You can follow [the same steps outlined in the README](https://github.com/yeelp/Distinct-Damage-Descriptions?tab=readme-ov-file#adding-distinct-damage-descriptions-as-a-dependency) to add DDD as a dependency using the CurseMaven plugin.

# What can I access with DDD?
Pretty much everything is accessible if you're working with DDD using Java since you have the whole project as a dependency. But here's a collection of things a modder is most likely to interact with: DDD's API, Events and Registries.

## API
DDD's API is primarily how you access all of DDD's capabilities. DDD's API is broken down into two components: and Accessor and a Mutator. The Accessor is the primary part you'd use; that's the one that has all methods to access capabilities. The mutator is used for registering custom capabilities.

DDD's API is accessed through its `DDDAPI` class, located in the `yeelp.distinctdamagedescriptions.api` package. The API is initialized during pre init. You then select which part of the API you're using. For example, accessing an IDamageDistribution using the API would look like
```java
DDDAPI.accessor.getDamageDistribution(thing);
```

### Accessing and Creating Capabilities
DDD's Accessor API is how you get access to the different capabilities. But note that not everything has every capability. For example, only shields will have a ShieldDistribution. Thus, API calls typically return their result wrapped in Java's [`Optional`](https://www.google.com/url?sa=t&source=web&rct=j&opi=89978449&url=https://docs.oracle.com/javase/8/docs/api/java/util/Optional.html&ved=2ahUKEwiOjaSaz6uQAxW-LtAFHVgnIzwQFnoECBkQAQ&usg=AOvVaw1NsIVpcjFo51KxWnBISjT4) for convenience to avoid having an `if null` style check every time you make an API call. Instead, you can make a call like:

```java
DDDAPI.accessor.getDamageDistribution(thing).ifPresent(...);
```

`Optional::ifPresent` takes a `Consumer` that acts upon the result *but only if it exists*, so you can avoid if statements that check if the result is null. If you aren't familiar with functional programming in Java, you'd set it up like this:

```java
DDDAPI.accessor.getDamageDistribution(thing).ifPresent((distribution) -> {
    //distribution will be the IDamageDistribution and will always be nonnull since this is only executed if it is present
});
```

Of course there's a bunch of other ways to use Java Optionals, so read the documentation if you're unfamiliar with it. DDD's API calls make heavy use of Optionals.

Alternatively, if you know ***for sure*** that something has a damage distribution, you can use `getDamageDistributionUnsafe` instead. This is *only* available for API calls that retrieve an `IDamageDistribution`. This API call **will not return null** if the capability isn't present, it will instead **throw an unchecked `NoSuchElementException`** since the `getDamageDistributionUnsafe` call just does a `getDamageDistribution` call and does an `Optional::get` on the result. The one thing the unsafe version does is check if the input argument is null first and throws a `NullPointerException` if it is. The "safe" versions of these calls allow null inputs. A null input is treated the same as an input that doesn't have the capability; in both instances, you get an Optional with a default capability, be it a default damage distribution, default shield distribution, etc. You get these results even if default distributions are disabled in the config. You can always check if a distribution is default or not with a simple `instanceof IDefaultDistribution`. Typically, you won't need this check since you'll want to operate on whatever distribution you get and default distributions work normally but throw `UnsupportedOperationException` on any kind of modification methods.

DDD's Mutator API is for registering custom capabilities. This would be for creating and registering your own implementations of `IDistribution` or `IDamageResistances` in instances where you want to create a DDD capability that is more dynamic than the usual capabilities. Capabilities can be updated with modifiers, but only in specific static ways. If you need dynamic updating of a capability, such as the way DDD's Tinker's Construct integration works, use DDD's Mutator API to register it. You will also need to register a capability distributor. You can write a capability distributor by extending `AbstractCapabilityDistributor`. This is parameterized by 3 parameters: the type of things that get the capability, the type of configuration for the capability and the type of capability.

To write the custom capability, if you're writing a custom `IDamageDistribution`, you may wish to consider extending `ModUpdatingDamageDistribution`, which has most of the framework already implemented.

The following sections describe the different capabilities DDD has and what can be done with them.

#### IDistribution
`IDistribution` is the root capability for `IDamageDistribution`, `IArmorDistribution` and `ShieldDistribution`.

An important thing to note is the difference between certain methods. Each method like `getWeight` has a version called `getBaseWeight`. The "base" version gets the base weights *before* any modifiers.

##### IDamageDistribution

##### IArmorResistances

##### ShieldDistribution

#### IDamageResistances

#### IMobCreatureType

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

