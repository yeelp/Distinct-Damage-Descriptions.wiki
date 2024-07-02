This page covers a set of examples on how you can use ZenScript with DDD to do some really cool things! It presents the examples in a walkthrough style guide.

This page also assumes the following:
- You understand the basics of how DDD works. If you don't, the [Config](https://github.com/yeelp/Distinct-Damage-Descriptions/wiki/Config) and [Damage Calculation Walkthrough](https://github.com/yeelp/Distinct-Damage-Descriptions/wiki/Damage-Calculations) are good primers.
- You know the basics of scripting with ZenScript in CraftTweaker. The 1.12.2 wiki for CraftTweaker is [here](https://docs.blamejared.com/1.12/en/index).
- You're familiar with the CraftTweaker features added by DDD. This wiki contains articles on all of those features.

## Skeleton Lightning Arrows
For this example, we'll give Skeletons the ability to "shoot lightning arrows" that inflict lightning damage instead of its regular damage, but only under certain conditions:
- The weather has to be thundering.
- The Skeleton and its target has to be in the rain or in water.

To start, we'll create a new `.zs` file. You can name it whatever you like. We'll be using ContentTweaker to [create a distribution](https://github.com/yeelp/Distinct-Damage-Descriptions/wiki/DistributionBuilder) and we'll define the *context* of that distribution to match the conditions we mentioned above. We'll use the `DistributionBuilder` to create our distribution, and we'll assign a weight of 1 (100%) to the built-in lightning damage.

```zenscript
#loader contenttweaker
#modloaded distinctdamagedescriptions

val dist = mods.ddd.distributions.DistributionBuilder.create("lightningArrow");

dist.setWeight(<dddtype:lightning>, 1);
```

That's the easy part, Now we need to set the distribution's context using the `isContextApplicable` ZenSetter. Remember, the distribution's [context function](https://github.com/yeelp/Distinct-Damage-Descriptions/wiki/DistributionBuilder#setting-the-distributions-context) is a function that returns `true` if the distribution should be used and `false` if it shouldn't. It takes this distribution (an [`ICustomDistribution`](https://github.com/yeelp/Distinct-Damage-Descriptions/wiki/ICustomDistribution)), the [`IDamageSource`](https://docs.blamejared.com/1.12/en/Vanilla/Damage/IDamageSource) involved and the ***attacked*** [`IEntityLivingBase`](https://docs.blamejared.com/1.12/en/Vanilla/Entities/IEntityLivingBase) (in this case, it will effectively represent the target our Skeleton is shooting). For this example, we'll assign the following names to these three parameters:
- `thisDist` will represent the `ICustomDistribution`.
- `src` will represent the `IDamageSource`.
- `target` will represent the attacked `IEntityLivingBase`.

We'll set up what are called "guard statements". If you want to check a series of conditions (like the conditions for our context function), using a series of nested if-else blocks can make the code harder to read. Guard statements fix that; instead of checking for the conditions we're looking for, we check for the *opposite*. Since our context function returns `false` when we don't want this distribution to apply, we'll use guard statements and return false. This may sound confusing - it's helpful to see it in action. We begin by handling each condition one at a time.

To determine if it is thundering, we're going to need some world info. Thankfully, all Entities keep a reference to their World, so we can take that route to determine if it is thundering. We also need to be weary because what if it is thundering in the Overworld but we're in the Nether? Will that make a difference? In order to avoid the whole fiasco, we'll add an additional check to make sure we're in what's called a surface world. Surface worlds are worlds like the Overworld, but not the Nether. This check might not be needed, but it doesn't hurt to have it just in case. If you have additional mods that add extra dimensions, this check may help this distribution from being use in dimensions where it really shouldn't activate.

```zenscript
if(!target.world.isSurfaceWorld() || !target.world.worldInfo.isThundering()) {
    return false;
}
```

This is our guard statement. If the target's world is NOT a surface world (so, if it isn't like the Overworld) **or** if it ISN'T thundering, then we definitely don't need to use this distribution, so we'll return false and be done with it. If it IS a surface world **and** it is thundering, then script execution won't enter this if block and it'll keep chugging along to the next part of our script. We've effectively filtered out the conditions of "not surface world" and "not thundering" from our context!

Next, lets check to make sure our Skeleton is the cause. A Skeleton will be the cause if the source is projectile damage (it shot the target) and the Skeleton was the true source (the immediate source would be the arrow that hit the target). We'll check the id of the `IEntityDefinition` of the target that was hit against the id of a Skeleton to see if they match, again with guard statements (the skeleton check could probably be done a bunch of different ways, this is just one of them).

```zenscript
if(!src.isProjectile() || src.trueSource.definition.id != <entity:minecraft:skeleton>.id) {
    return false;
}
```

Lastly, the check for in rain or water. Thankfully, Entities track if they are wet on their own, so there's no additional work to do. Just check if both the Skeleton and the target are wet.

```zenscript
if(!src.trueSource.isWet() || !target.isWet()) {
    return false;
}
```

If execution passes those three guard statements, then that means the target is in a surface world that is thundering, the damage the target took came from an arrow shot by a Skeleton and both the Skeleton and the target are wet (so they must be in the rain or in water). That sounds like our context! After the third guard statement, we can just `return true`. Remember to `build()` the distribution after or it won't work in game!

Altogether, our script looks like this:
```zenscript
#loader contenttweaker
#modloaded distinctdamagedescriptions

val dist = mods.ddd.distributions.DistributionBuilder.create("lightningArrow");

dist.setWeight(<dddtype:lightning>, 1);
dist.isContextApplicable = function(thisDist, src, target) {
    //Check for thundering, also check for surface world (like the Overworld)
    if(!target.world.isSurfaceWorld() || !target.world.worldInfo.isThundering()) {
        return false;
    }
    //check for projectile damage, and if a Skeleton was the cause
    if(!src.isProjectile() || src.trueSource.definition.id != <entity:minecraft:skeleton>.id) {
        return false;
    }
    //check if both targets are wet
    if(!src.trueSource.isWet() || !target.isWet()) {
        return false;
    }
    return true;
};
dist.build();
```