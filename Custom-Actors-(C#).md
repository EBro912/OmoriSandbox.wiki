# Creating Custom Actors in C#
Note: This tutorial will be using the example mod detailed in the [C# Tutorial](https://github.com/EBro912/OmoriSandbox/wiki/Getting-Started-with-C%23-Modding).

Creating an actor in a C# is actually quite similar to creating on in JSON, with a couple of differences. It's highly recommended you place each of your modded actors into their own `.cs` file. This tutorial will be using `Tony.cs` as an example.

### Creating a PartyMember
All modded actors must inherit the `PartyMember` class, which is the base class used for all party members in OmoriSandbox.

The PartyMember class has some required variable overrides that must be overridden in order for the actor to be considered valid, quite similar to the JSON structure:

- `Name` string: The name of your actor. This is how it will be shown in the in-game editor.
- `Animation` SpriteFrames: A Godot SpriteFrames object containing all of the animations for the actor. It is highly recommended you use the SpriteFramesBuilder in order to build your actor's animations.
- `HPTree` int[]: The actor's Max HP stat at each level.
- `JuiceTree` int[]: The actor's Max Juice stat at each level.
- `ATKTree` int[]: The actor's ATK stat at each level.
- `DEFTree` int[]: The actor's DEF stat at each level.
- `SPDTree` int[]: The actor's SPD stat at each level.
- `BaseLuck` int: A *single value* denoting the actor's luck stat, as in OMORI luck stats do not increase per level.
- `InvalidStates` string[]: A JSON array of each state (emotion) that the actor **cannot feel**.
- `realWorld` bool: A `true`/`false` value denoting if this actor is considered a "real world" actor.

### Optional Overrides
The PartyMember class also provides optional override methods to further customize your actor:

- `bool IsStateValid(string)`
   - Returns `true` if the provided state is valid, as in it is not in the `InvalidStates` list. Recommended not to override this unless you know what you're doing.

- `Task OnStartOfBattle()`
   - An awaitable task fired at the very start of the battle. Used for processing start of battle logic, such as Hero checking for the HERO's TROPHY.

- `Task OnEndOfBattle(bool)`
   - An awaitable task fired when the battle ends. The provided `bool` will be `true` if the party wins, and `false` if the enemies win.

### Example Tony.cs
An example modded actor `Tony` can be found below, utilizing the `SpriteFramesBuilder` in order to build the animations.

```
using Godot;
using OmoriSandbox.Actors;
using OmoriSandbox.Modding;

namespace OmoriSandboxSampleMod
{
    public class Tony : PartyMember
    {
        public override string Name => "Tony";
        public override SpriteFrames Animation => new SpriteFramesBuilder("ExampleDllMod/sprites/tony.png", 106, 106) // actors use 106x106
            .AddEmotion("angry", 12, 42, 43, 44, 45, 46, 47, 48, 49, 50)
            .AddEmotion("depressed", 12, 22, 23)
            .AddEmotion("ecstatic", 12, 12, 11, 10, 9, 8, 7, 6, 5, 4, 3, 2)
            .AddEmotion("enraged", 12, 33, 34, 35, 36, 37, 38, 39, 40, 41)
            .AddEmotion("happy", 12, 26, 27)
            .AddEmotion("hurt", 12, 31, 30, 29, 28, 32)
            .AddEmotion("neutral", 12, 24, 25)
            .AddEmotion("sad", 12, 22, 23)
            .AddEmotion("toast", 4.5, 51, 52, 53)
            .AddEmotion("victory", 12, 12, 11, 10, 9, 8, 7, 6, 5, 4, 3, 2)
            .Build();

        public override int[] HPTree => new[] [37, 38, 40, 42, 47];
        public override int[] JuiceTree => new[] [25, 31, 33, 37, 41];
        public override int[] ATKTree => [4, 5, 6, 8, 9 ];
        public override int[] DEFTree => [4, 5, 5, 6, 7];
        public override int[] SPDTree => [5, 6, 9, 12, 15];
        public override int BaseLuck => 7;

        public override string[] InvalidStates => ["miserable", "manic", "furious", "stressed"];

        public override bool IsRealWorld => false;
    }
}
```

You can then register the modded actor in your `OnLoad` method:

```
public override void OnLoad() {
     RegisterPartyMember<Tony>("Tony");
}```
