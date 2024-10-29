IsModifierApplicableForEntityLivingBase is a function type used in DDD's [MobDamageModifierBuilder](https://github.com/yeelp/Distinct-Damage-Descriptions/wiki/MobDamageModifierBuilder) and [ResistancesModifierBuilder](https://github.com/yeelp/Distinct-Damage-Descriptions/wiki/ResistancesModifierBuilder). It is a function with the following signature:
```
boolean handle(IEntityLivingBase)
```
It returns true if the modifier applies to the mob.
