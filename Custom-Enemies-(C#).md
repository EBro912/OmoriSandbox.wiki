# Creating Custom Enemies in C#
Creating an enemy in a C# is also similar to creating on in JSON, with a couple of differences. It's highly recommended you place each of your modded enemies into their own `.cs` file.

### Creating an Enemy
All modded enemies must inherit the `Enemy` class, which is the base class used for all enemies in OmoriSandbox.

The Enemy class has some required variable overrides that must be overridden in order for the enemy to be considered valid:

- `Name` string: The name of your enemy.
- `Animation` SpriteFrames: A Godot SpriteFrames object containing all of the animations for the enemy. It is highly recommended you use the [SpriteFramesBuilder](https://github.com/EBro912/OmoriSandbox/wiki/SpriteFramesBuilder) in order to build your enemy's animations.
- `Stats` Stats: A Stats struct containing all of the enemy's stats in a neat bundle. Follows the same order as normal (HP, Juice, ATK, etc.)
- `EquippedSkills` string[]: A list of skills that the enemy has equipped.
- `bool IsStateValid(string)`: While this method is optional for actors, it is required for enemies as many boss implementations rely on this method. Can simply return `true` for any state you want the enemy to be able to have. Must have at least `neutral` and `toast`.
- `BattleCommand ProcessAI()`: This method handles all of the enemy AI. Recommended to have a `switch` with all of the emotions you want to have logic for, and a `default` case for any other state like neutral.

### Helper Methods
The Enemy class has some helper methods to make methods like `ProcessAI()` easier to implement.

- `int Roll()`
   - Returns a number between 0 and 100 (inclusive). Useful for shorthanding skill logic.

- `PartyMember SelectTarget()`
   - Returns a `PartyMember` that your enemy can target for skills. This method can also be overridden if you want custom targeting behavior.

- `IReadOnlyList<PartyMember> SelectTargets(int)`
   - Returns X amount of random `PartyMember`s that your enemy can target for skills. This method can also be overridden if you want custom targeting behavior.

- `IReadOnlyList<PartyMember> SelectAllTargets()`
   - Returns all `PartyMember`s that your enemy can target for skills. This method can also be overridden if you want custom targeting behavior.

- `Enemy SelectEnemy()`
   - Returns an `Enemy` that your enemy can target for skills. This method can also be overridden if you want custom targeting behavior.

- `IReadOnlyList<Enemy> SelectAllEnemies()`
   - Returns all `Enemy`s that your enemy can target for skills. This method can also be overridden if you want custom targeting behavior.

### Optional Overrides
The Enemy class also provides optional override methods to further customize your enemy.

- `Task ProcessBattleConditions()`
   - An awaitable task that gets run at the end of each character's turn. Useful for things like bosses that need to do HP checks and dialogue.

- `Task ProcessStartOfTurn()`
   - An awaitable task that gets run at the start of each turn.

- `Task ProcessEndOfTurn()`
   - An awaitable task that gets run at the end of each turn.

- `Task OnStartOfBattle()`
   - An awaitable task fired at the very start of the battle. Used for processing start of battle logic, such as boss dialogue.

- `Task OnEndOfBattle(bool)`
   - An awaitable task fired when the battle ends. The provided `bool` will be `true` if the party wins, and `false` if the enemies win.

### Examples
In lieu of pasting code directly here, linked are some good examples of how to implement basic enemies up to fully custom bosses based off of vanilla Omori enemies. Note that these implementations use premade SpriteFrames and do not utilize the SpriteFramesBuilder.

- Basic Enemy: [LostSproutMole](https://github.com/EBro912/OmoriSandbox/blob/master/scripts/enemy/LostSproutMole.cs)
- Basic Boss: [Boss](https://github.com/EBro912/OmoriSandbox/blob/master/scripts/enemy/Boss.cs)
- Boss with Custom Behavior: [Mutantheart](https://github.com/EBro912/OmoriSandbox/blob/master/scripts/enemy/Mutantheart.cs)
- Boss with Custom States: [Sweetheart](https://github.com/EBro912/OmoriSandbox/blob/master/scripts/enemy/Sweetheart.cs)

You can then register your custom enemy in your `OnLoad()` method:
```
public override void OnLoad() {
     RegisterEnemy<MyEnemy>("MyEnemy");
}