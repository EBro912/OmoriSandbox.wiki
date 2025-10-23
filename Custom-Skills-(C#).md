# Creating Custom Skills in C#
Unlike actors and enemies, custom Skills are created via constructor instead of being in their own class. This allows multiple skills to easily be created on the fly and registered.

### Required Arguments
- `name` string: The name of the skill. If your skill is not `hidden`, make sure this is in uppercase.
- `description` string: The description of the skill. Long skill descriptions will be shrunk to fit in the battle log box, however it is still recommended to use the `\n` character if your description is long.
- `target` SkillTarget: What your skill can target. This is mainly used for user input targeting logic.
- `effect` Func<Actor, Actor, Task>: A function that is run whenever the skill is used. Can be used to handle battle log, damage, etc.
- `cost` int: The amount of Juice this skill costs to use.

### Optional Arguments
- `hidden` bool: If `true`, the skill will be hidden in the skill menu. Defaults to `false`.
- `goesFirst` bool: If `true, the skill will go before any other character's skills. Defaults to `false`.

### Examples
The following is an example of a skill that has a single-target and a multi-target, using Omori's basic attack and skills as an example:

```
new Skill(
	name: "OAttack",
	description: "Basic Attack",
	target: SkillTarget.Enemy,
	cost: 0,
	effect: async (self, target) =>
	{
		await Task.Delay(1000);
		await AnimationManager.Instance.WaitForAnimation(3, target);
		BattleLogManager.Instance.QueueMessage(self, target, "[actor] attacks [target]!");
		BattleManager.Instance.Damage(self, target, () => { return self.CurrentStats.ATK * 2 - target.CurrentStats.DEF; }, false);
	},
	hidden: true
);

new Skill(
			name: "HACK AWAY",
			description: "Attacks 3 times, hitting random foes.\nCost: 30",
			target: SkillTarget.AllEnemies,
			cost: 30,
			effect: async (self, target) =>
			{
				await AnimationManager.Instance.WaitForScreenAnimation(6, true);
				BattleLogManager.Instance.QueueMessage(self, target, "[actor] slashes wildly!");
				List<Enemy> allEnemies = BattleManager.Instance.GetAllEnemies();
				List<Enemy> targets = [];
				for (int i = 0; i < 3; i++)
				{
					targets.Add(allEnemies[GameManager.Instance.Random.RandiRange(0, allEnemies.Count - 1)]);
				}
				foreach (Enemy enemy in targets)
				{
// Important note: for multi-target attacks, the `target` value is `null`. Make sure to use the value from the for-loop if you are targeting multiple enemies
					BattleManager.Instance.Damage(self, enemy, () =>
					{
						if (self.CurrentState == "angry" || self.CurrentState == "enraged" || self.CurrentState == "furious")
						{
							return self.CurrentStats.ATK * 2.25f - enemy.CurrentStats.DEF;
						}
						return self.CurrentStats.ATK * 2f - enemy.CurrentStats.DEF;
					}, false);
				}
			}
		);
```

You can then register your custom skills in your mod's `OnLoad()` method. You can either pass in a skill variable or build it on the fly:
```
public override void OnLoad() {
     // using variable
     Skill basicAttack = new Skill(// ...);
     RegisterSkill("OAttack", basicAttack);
     // on the fly
     RegisterSkill("HackAway", new Skill(// ...));
}
