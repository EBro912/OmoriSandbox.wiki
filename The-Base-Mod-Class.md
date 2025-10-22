# The Mod Class
The base `Mod` class contains many helper functions that your mod can use to register custom content and hook into various parts of the game.

The following methods are available:

### Overrides
- `void OnLoad()`
   - Fired when OmoriSandbox first loads your mod. All of your main logic, such as registering content, should go in here.

- `void OnUnload()`
   - Fired when OmoriSandbox unloads your mod when the game is closed.

- `void OnProcess(double)`
   - Fired when Godot calls the `_Process` method each frame. The `delta` value passed in is the amount of delta time between the previous frame and the current one.

### Registering Content
- `void RegisterPartyMember<T>(string) where T : PartyMember`
   - Registers an actor class that inherits PartyMember to the game's internal Database.
   - Example: `RegisterPartyMember<MyActor>("MyActor")`

- `void RegisterEnemy<T>(string) where T : Enemy`
   - Registers an enemy class that inherits Enemy to the game's internal Database.
   - Example: `RegisterPartyMember<MyEnemy>("MyEnemy")`

- `void RegisterSkill(string, Skill)`
   - Registers a new Skill to the game's internal Database.
   - Example: `RegisterSkill("MySkill", new Skill(// ...))`

- `void RegisterItem(string, Item)`
   - Registers a new Item to the game's internal Database.
   - Example: `RegisterItem("MyItem", new Item(// ...))`

- `void RegisterWeapon(string, Weapon)`
   - Registers a new Weapon to the game's internal Database.
   - Example: `RegisterWeapon("MyWeapon", new Weapon(// ...))`

- `void RegisterCharm(string, Charm)`
   - Registers a new Charm to the game's internal Database.
   - Example: `RegisterSkill("MyCharm", new Charm(// ...))`

- `void RegisterStatModifier(string, Func<StatModifier> func)`
   - Registers a new StatModifier to the game's internal Database. Takes in a `Func` to allow constructor parameters, if desired.
   - Example: `RegisterStatModifier("MyStatModifier", () => new MyStatModifier())`