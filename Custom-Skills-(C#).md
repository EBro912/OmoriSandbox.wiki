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
The following is an example of a skill that has a single-target and a multi-target, using Omori's basic attack and skills as an example. Note the use of `targets` instead of `target` in Hack Away, as skills that have multiple targets will pass in a `IReadOnlyList<Actor>`.:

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
			effect: async (self, targets) =>
			{
				await AnimationManager.Instance.WaitForScreenAnimation(6, targets[0] is Enemy);
				BattleLogManager.Instance.QueueMessage(self, "[actor] slashes wildly!");
				List<Actor> randomTargets = [];
				for (int i = 0; i < 3; i++)
				{
					randomTargets.Add(targets[GameManager.Instance.Random.RandiRange(0, targets.Count - 1)]);
				}
				foreach (Actor enemy in randomTargets)
				{
					Actor target = enemy;
					if (target.CurrentHP == 0)
						target = randomTargets.FirstOrDefault(x => x.CurrentHP > 0, target);
					BattleManager.Instance.Damage(self, target, () =>
					{
						if (self.CurrentState is "angry" or "enraged" or "furious")
						{
							return self.CurrentStats.ATK * 2.25f - target.CurrentStats.DEF;
						}
						return self.CurrentStats.ATK * 2f - target.CurrentStats.DEF;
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
