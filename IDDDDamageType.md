An IDDDDamageType is a CraftTweaker representation of a DDD damage type.

### Importing the package
It might be required for you to import the package if you encounter any issues (like casting a Array), so better be safe that sorry and add the import

```zenscript
import mods.ddd.damagetypes.IDDDDamageType;
```

### How to Get One
The most common way to get a damage type is to use DDD's damage type bracket handler. The bracket handler is denoted with `dddtype` followed by the **internal** type name, ***without*** the "ddd_" prefix.

```zenscript
<dddtype:internal_name>; //General form

<dddtype:force>; //The built in Force damage type
```

### What can you do with it?
DDD damage types have no ZenSetters, only ZenGetters, which can let you learn a bit more information about the type. Typically, this will be used when iterating over a list of unknown types.

### Methods

#### ZenGetters
| ZenGetter | Return Type | Notes |
|:----------|:------------|:------|
|internalName|string      |This is the internal type name, with the "ddd_" prefix|
|name       |string       |This is the display name|
|type       |string       |This is the type category. This returns either "PHYSICAL" if the type is physical or "SPECIAL" if not. Out of the built in damage types, the built in Slashing, Piercing and Bludgeoning damage types will return "PHYSICAL". The rest of the built in types return "SPECIAL"|
|distribution|[IDamageDistribution](https://github.com/yeelp/Distinct-Damage-Descriptions/wiki/IDamageDistribution)|This returns a damage distribution that distributes all damage to just this type|

#### Static ZenMethods
Static ZenMethods have to be called on the ZenClass
- List&lt;IDDDDamageType&gt; getAllTypes();
   - Gets a list of all of DDD's damage types.