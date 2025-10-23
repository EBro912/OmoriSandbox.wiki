# Creating Custom Stat Modifiers in C#
OmoriSandbox refers to the RPGMaker "states" as `StatModifiers`. These are the meat and bones of much of the functionality in battles, so being able to create custom states is a very powerful tool. Stat Modifiers can be split into a couple of categories:

## Stat Modifier
The most basic modifier is the `StatModifier`, which provides a list of `StatBonuses` to whoever the bonus is applied to. It can optionally accept a number of turns so that the modifier gets removed after the given number of turns. 

The base stat modifier class provides a couple of constructors, methods, and overrides

### Constructors
- `StatModifier(params StatBonus)`
  - Creates a new stat modifier that provides all of its StatBonuses indefinitely. Must be removed manually.

- `StatModifier(int, params StatBonus)`
  - Creates a new stat modifier that provides all of its StatBonuses for the given number of turns before being removed.

### Methods
- `SetTurnsLeft(int)`
   - Sets the number of turns left on the StatModifier, if it has turns. Will be clamped to the internal `MaxTurns` value set when the modifier was first created.

- `DecreaseTurns()`
   - Decrements the number of turns left on this modifier by 1. Does not handle any removal logic.

### Overrides
- `OnAdd()`
   - Called whenever the StatModifier is first given to a character.

- `ApplyStats(ref Stats)`
   - Called when the StatBonuses need to be applied to the given Stats. Can be overriden for custom behavior.

- `OverrideDamage(ref float, Actor, Actor, bool)`
   - Called twice when processing damage. Can be used to override the current `damage` value. Provides the `attacker` and `defender` actors, as well as `isAttacking` which is `true` when this method is called during the attacker step of the damage calculation.

- `string OverrideEmotion()`
   - Called when processing emotions during damage calculation to override an actor's emotion in the calculation.

## Tier Stat Modifier
The tier stat modifier is a built-in extension of the stat modifier. Instead of providing each StatBonus at once, each entry in the `params StatBonus` will provide that bonus when the tier matches the index. So for instance, if the modifier is at tier 2, the StatBonus at index 1 will be provided (as C# is 0-indexed). The tier stat modifier offers the same constructors, methods, and overrides as a base stat modifier, as well as some new ones:

### Methods
- `WithMessages(string, string)`
   - Allows setting a `success` and `failure` message to this modifier. Note that only the last portion of the sentence needs to be provided, e.g. `"ATTACK rose!"` and `"ATTACK cannot go any higher!"`.

- `bool SetTier(int tier)`
   - Forces the tier of the modifier to be the given tier. By default, all tier stat modifiers start at tier 1. Returns `true` if the tier change is successful.

- `bool IncreaseTier()`
   - Increments the tier of the modifier by one. Returns `true` if the tier increase is successful.

## Custom Stat Modifiers
Custom stat modifiers can be created to do all sorts of things during battle. Either `StatModifier` or `TierStatModifier` can be inherited by your custom stat modifier class. An example custom modifier is the stat modifier used by the "Guard" skill. As shown below, a stat modifier does not need to provide any stat bonuses at all, if desired.

```
public sealed class GuardStatModifier : StatModifier
{
    public GuardStatModifier(int turns, params StatBonus[] bonuses) : base(turns, bonuses) { }
    public override void OverrideDamage(ref float damage, Actor attacker, Actor defender, bool isAttacking)
    {
        if (!isAttacking)
            damage *= 0.5f;
    }
}
```

### Registering Stat Modifiers
Registering stat modifiers is a little different as each one is passed in as an anonymous function in order to create a new instance of the StatModifier every time it is applied to an actor. Nonetheless, the registering process is still pretty straightforward in the `OnLoad()` method:
```
public override void OnLoad() {
     // regular stat modifier provides all bonuses at once
     RegisterStatModifier("MyModifier", () => new StatModifier(new StatBonus(StatType.LCK, 2f), new StatBonus(StatType.SPD, 1.25f), new StatBonus(StatType.HIT, -10));
     // tier stat modifier provides the bonus matching the current tier
     RegisterStatModifier("MyTierModifier", () => new TierStatModifier(6, new StatBonus(StatType.ATK, 1.1f), new StatBonus(StatType.ATK, 1.25f), new StatBonus(StatType.ATK, 1.5f)).WithMessages("ATTACK rose!", "ATTACK cannot go\nany higher!"));
     // if your stat modifier uses a custom class, simply call the constructor
     // here we can use the base StatModifier constructor to make our Guard last for 1 turn
     RegisterStatModifier("MyCustomGuard", () => new GuardStatModifier(1));
}