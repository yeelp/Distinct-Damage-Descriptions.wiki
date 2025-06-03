DDD can integrate with Thaumcraft to add customizable distributions to Auromancy spells and special distributions for Taint and Liquid Death.

In order to use DDD's Thaumcraft integration, you need to have Fermium Booter installed.

## Aspect Distributions
Each Aspect is assigned a damage distribution. When casting an Auromancy spell that deals damage, the Aspects that have nodes that deal the damage in the spell have their damage distributions averaged together and that average becomes the damage distribution of the spell.

For example, take a focus that has Aer and Vitium nodes. Both of these nodes inflict damage. The Aer Aspect has a damage distribution of 100% Bludegoning and the Vitium Aspect has a damage distribution of 40% Force, 30% Necrotic and 30% Psychic. Both of these distributions are averaged together to have a final distribution of 50% Bludgeoning, 20% Force, 15% Necrotic and 15% Psychic. Any other nodes in that spell that don't deal damage have no effect on the damage distribution.

## Special Distributions

DDD adds configurable distributions for the following sources:

- Taint - defaults to 50% Force, 50% Psychic
- Liquid Death - 100% Necrotic
