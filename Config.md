This page documents formatting for the config file. It does not explain every config option, as the in game tooltips in the config menu should be more than sufficient. While the config file is large, it is encouraged to read what all the options do so you know how to config DDD exactly how you want it.

# General Formatting.
**Damage Types**: When referring to damage types in the config. They must be prepended with a `ddd_` prefix. Examples include `ddd_fire`, `ddd_force` etc. The exception is for slashing, piercing and bludgeoning. While they can be referred to with `ddd_slashing`, `ddd_piercing` and `ddd_bludgeoning`, you can use the following shorthand: `s` for slashing, `p` for piercing and `b` for bludgeoning. When part of the config mentions needing a damage type, it will always follow these rules.

## Damage Configs
Configs for damage entries includes Weapon/Item base damage, Projectile damage and Entity damage. Each entry will have a list of tuples `(t, a)` where:
- `t` is a damage type.
- `a` is an amount. This is the weight of that damage type in the damage distribution.

***ALL WEIGHTS MUST ADD TO 1!!*** DDD will crash and not boot with an `InvariantViolationException` if the weights do not add to 1! Double check your config entries! You can also check Minecraft's output log as well, as DDD will mention which config entries are malformed.

A valid entry would be `minecraft:wooden_sword;[(s, 0.5), (b, 0.5)]`.

### Projectile Items
Projectiles can also specify which items' tooltips their damage distribution should be shown on.

## Resistance Configs
Resistance configs needn't have all their weights add to 1, unlike damage configs. The resistance configs are formatted the same way as the damage configs otherwise.

### Mob Immunities
Mob immunities are put in a list after the list of resistances. It is a list of damage types.

## Mod Compat Config
For mod compat config entries, it is recommended to look at the default config values included. Typically they will require some sort of identifier and a distribution, as specified above for damage distributions. It should be formatted the same way.

## Developer Mode
Different from enabling debug mode, which is just a simple toggleable option in the config, Developer Mode aims to make debugging and designing configs easier. All configs are found under the `dev` category in the config. Developer Mode can also be used to show errors in the config upon joining the world, which can help with debugging.

First, the Developer Mode itself has to be enabled. This option exists to quickly turn on or off Developer Mode while keeping the existing settings. Once enabled, DDD will fire callbacks for events passed to its `DeveloperModeKernel`. These callbacks take the event and parse information from it to print to the console and/or chat.

There are a handful of Developer Mode callbacks, but the default ones include:

- Attack
- Hurt
- Damage
- Determine Damage
- Gather Defenses
- Shield Block
- Update Adaptive Resistances

### Attack
The Attack info callback fires on Forge's `LivingAttackEvent`, after DDD performs its usual [Attack stage calculations](https://github.com/yeelp/Distinct-Damage-Descriptions/wiki/Damage-Calculations#attack-stage). It will list the current direct attacker, true attacker (which would be the source of the projectile if there was one), defender (entity that was hit), the damage source and the current damage.

### Hurt
The Hurt info callback fires on Forge's `LivingHurtEvent`, after DDD performs its usual [Hurt stage calculations](https://github.com/yeelp/Distinct-Damage-Descriptions/wiki/Damage-Calculations#hurt-stage). It will list the change in armor values the defender receives from their armor's Armor Distributions (also called Armor Effectiveness). It will then list the current damage (as other listeners to the event may change the damage).

### Damage
The Damage info callback fires on Forge's `LivingDamageEvent`, after DDD performs its usual [Damage stage calculations](https://github.com/yeelp/Distinct-Damage-Descriptions/wiki/Damage-Calculations#damage-stage). It will list the final damage the damaged mob took after resistances and immunities.

### Determine Damage
The Determine Damage callback fires on DDD's [`DetermineDamageEvent`](https://github.com/yeelp/Distinct-Damage-Descriptions/wiki/For-Modders#determinedamageevent). It will list the breakdown of the classified damage.

### Gather Defenses
The Gather Defenses callback fires on DDD's [`GatherDefensesEvent`](https://github.com/yeelp/Distinct-Damage-Descriptions/wiki/For-Modders#gatherdefensesevent). It will list the current set of resistances and immunities the defending mob is using for this damage calculation.

### Shield Block
The Shield Block callback fires on DDD's [`ShieldBlockEvent`](https://github.com/yeelp/Distinct-Damage-Descriptions/wiki/For-Modders#shieldblockevent). It will list whether some other listener canceled the event, thus disabling shield blocking for this damage calculation. If not canceled, this callback will then list the currently used Shield Distribution's weights.

### Update Adaptive Resistances
The Update Adaptive Resistances callback fires on DDD's [`UpdateAdaptiveResistancesEvent`](https://github.com/yeelp/Distinct-Damage-Descriptions/wiki/For-Modders#updateadaptiveresistanceevent). It will list if the mob is adaptive (or was forced to adapt), or if the mob isn't adaptive or was forced to not adapt. If adaptability is the default behaviour for this mob (or was forced) and this mob did adapt, this callback will also list the types the mob adapted to.