# Creating Custom Charms and Weapons in C#

### Weapons
Weapons are extremely simple to create, only requiring a `name` and a `Stats` struct detailing the stats that the weapon provides. The only important thing to note is that most OMORI weapons provide a `hit` stat of `100`. If your weapon does not provide a `hit` stat, your actor will have a hit rate of 0 and will never land an attack with the weapon equipped.

You can register a weapon in your mod's `OnLoad()` method:
```
public override void OnLoad() {
     RegisterWeapon("My Weapon", new Weapon("My Weapon", new Stats(atk: 5, hit: 100)));
}
```

### Charms
Charms are also similar to creating Weapons, with the most basic charms only requiring a `name` and a `StatBonus`. However, the Charm class offers additional constructors for extended functionality. 

### Charm Constructors
- `Charm(string, StatBonus)`
   - The most basic charm, only requiring a `name` and a `StatBonus` the charm provides.

- `Charm(string, StatBonus[])`
   - A charm that provides multiple `StatBonus`es.

- `Charm(string, Func<StatBonus[]>)`
   - A charm that allows custom code to run in the `func` whenever the charm needs to return its stats.

- `Charm(string, StatBonus[], Action<Actor>)`
   - A charm that allows custom code to run in the `func` whenever the battle first starts, while also providing stats.

- `Charm(string, Func<StatBonus[]>, Action<Actor>)`
   - A charm that allows custom code to run in the `func` whenever the charm returns its stats AND whenever the battle first starts.

### Examples
The following code shows a few examples of the above constructors based off of base game OMORI charms:
```
// basic charm
new Charm("3-leaf Clover", new StatBonus(StatType.LCK, 3));
// charm that uses a function to capture the Energy Meter
new Charm("5-leaf Clover", () =>
		{
			return [new StatBonus(StatType.LCK, 2 + BattleManager.Instance.Energy)];
		});
// charm that gives an emotion at the start of the battle
new Charm("Daisy", new StatBonus(StatType.HP, 10), (actor) =>
		{
			actor.SetState("happy", true);
		});
```

You can then register your custom charms in your mod's `OnLoad()` method. You can either pass in a skill variable or build it on the fly:
```
public override void OnLoad() {
     // using variable
     Charm charm = new Charm(// ...);
     RegisterCharm("MyCharm", charm);
     // on the fly
     RegisterCharm("OtherCharm", new Charm(// ...));
}
