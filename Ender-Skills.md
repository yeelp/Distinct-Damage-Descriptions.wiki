DDD integrates with Ender Skills to add damage distributions to the different Skills in Ender Skills.

Skills inflict damage in two different ways. Directly and indirectly. DDD has a separate config list for each. There's also a few Skills that behave a little differently and as such are handled individually. By default, Skills not listed will inflict force damage.

To tell if a Skill inflicts damage directly or indirectly, you can use the Show Skill Type Info option and the Show Skill Name Info option in the Ender Skills section of DDD's config. You will be required to enable DDD's Developer Mode. Then use the Skill in game and DDD will display the information about it.

### Exceptions
There are 4 Skills in Ender Skills that behave differently and need to be handled separately.

#### Shadow
The Shadow Skill causes another shadow copy to inflict extra damage. You specify what distribution this extra damage has in the Shadow Distribution entry.

#### Smash
The Smash Skill inflicts damage using a different damage source then the rest of the Skills. You specify the distribution the Smash Skill uses in the Smash Distribution entry.

#### Thorny
The Thorny Skill can be configured to inflict piercing damage similar to the extra distribution Guardians use to inflict piercing damage when they are attacked with their spines protruding.

However, the Thorny skill inflicts damage similar to the Thorns enchantment so if this configuration option is disabled, Thorny will be treated as if it were the Thorns enchantment (since mechanically it is the same) and will use whatever distribution the Thorns enchantment uses (which by default is force damage).

Having the Thorny Skill active while having the Thorns enchantment will have any damage inflicted via Thorns or Thorny count as piercing damage, ad the distribution Thorny uses has higher priority over the Thorns enchantment.

#### Syphon
Syphon inflicts damage in a slightly different way compared to other Skills. It has a separate distribution entry in the config. A future version of Ender Skills may change this, so if you can get Syphon to work by defining it with the rest of the Skill Distributions, then you don't need to enable the option to use the separate Syphon Distribution.

### Blackflame
The Blackflame effect in Ender Skills deals damage the same way falling in the void does. DDD purposefully doesn't categorize damage inflicted by falling in the void so players don't accidentally end up immune to the damage. As such, damage dealt through this effect doesn't count as any type of damage.