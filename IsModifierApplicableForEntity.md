isModifierApplicableForEntity is a function type used in DDD's [ProjectileModifierBuilder](https://github.com/yeelp/Distinct-Damage-Descriptions/wiki/ProjectileModifierBuilder). It is a function with the following signature:
```
boolean handle(IEntity)
```
It returns true if the modifier applies to the entity (which would be a projectile).