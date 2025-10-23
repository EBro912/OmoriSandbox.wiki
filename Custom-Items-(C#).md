# Creating Custom Items in C#
Like skills, Items are created via constructor and do not need to be put in their own class. Since Items are basically fancy skills, they are created very similarly to skills.

Currently, item icons from the base game are not supported.

### Required Arguments
- `name` string: The name of the item.
- `description` string: The description of the item. Long item descriptions will be shrunk to fit in the battle log box, however it is still recommended to use the `\n` character if your description is long.
- `target` SkillTarget: What your item can target. This is mainly used for user input targeting logic.
- `effect` Func<Actor, Actor, Task>: A function that is run whenever the item is used. Can be used to handle battle log, healing, etc.

### Optional Arguments
- `isToy` bool: If `true`, this item will be considered a Toy. Otherwise, it will be considered a Snack.

### Example:
The following is a basic example of a Snack that provides healing.

```
new Item(
			name: "MY ITEM",
			description: "This item does really cool stuff",
			target: SkillTarget.Ally,
			effect: async (self, target) =>
			{
				BattleLogManager.Instance.QueueMessage(self, target, $"[actor] uses MY ITEM!");
				AnimationManager.Instance.PlayAnimation(212, target, false);
				int heal = 50;
                    // check for Hero weapons
				if (BattleManager.Instance.GetAllPartyMembers().Any(x => x.Actor.Weapon.Name == "Frying Pan" || x.Actor.Weapon.Name == "Ol' Reliable"))
					heal = (int)Math.Round(heal * 1.5f, MidpointRounding.AwayFromZero);
				target.Heal(heal);
				BattleManager.Instance.SpawnDamageNumber(heal, target.CenterPoint, DamageType.Heal);
				BattleLogManager.Instance.QueueMessage(self, target, $"[target] recovered {heal} HEART!");
				await Task.CompletedTask;
			}
		);
```

You can then register your custom items in your mod's `OnLoad()` method. You can either pass in a item variable or build it on the fly:
```
public override void OnLoad() {
     // using variable
     Item basicItem = new Item(// ...);
     RegisterItem("BasicItem", basicItem);
     // on the fly
     RegisterItem("OtherItem", new Item(// ...));
}