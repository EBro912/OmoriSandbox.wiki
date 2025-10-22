# Creating Custom Enemies in JSON
Custom enemy JSON is similar to Custom actor JSON, with a few differences. Again, all fields are **required** and leaving any of the following fields blank will cause your custom enemy to not be loaded.

- `name`: The name of your actor. This is how it will be shown in the in-game editor.
- `atlas`: The file path to the enemy's atlas (spritesheet). It is recommended you read about [OmoriSandbox Atlases](https://github.com/EBro912/OmoriSandbox/wiki/JSON-Modding#atlases) if you have not already.
- `width`: The width, in pixels, of each "frame" of animation in the atlas.
- `height`: The height, in pixels, of each "frame" of animation in the atlas.
- `animation`: A JSON array containing each emotion's animation. All enemies MUST at least have animations for `neutral`, `hurt`, and `toast`, all other emotion animations are optional. Each animation entry contains the following fields:
   - `emotion`: The emotion that this animation applies to.
   - `fps`: The frames-per-second of the animations. Most vanilla enemy animations use an FPS of `5`.
   - `frames`: A JSON array containing the atlas indicies of the animation.
- `hp`: A single value denoting the enemy's HP.
- `juice`: A single value denoting the enemy's Juice.
- `atk`: A single value denoting the enemy's ATK.
- `def`: A single value denoting the enemy's DEF.
- `spd`: A single value denoting the enemy's SPD.
- `lck`: A single value denoting the enemy's LCK.
- `hit`: A single value denoting the enemy's HIT RATE. Most enemies use a value of `95`.
- `invalidStates`: A JSON array of each state (emotion) that the enemy **cannot feel**.
- `equippedSkills`: A JSON array of skills that the enemy has equipped. You can use the in-game skill search to find the skill IDs. Most OmoriSandbox enemy skills use the format of `InitialsSkillName`, such as `LSMRunAround` for the Lost Sprout Mole's Run Around skill.
- `ai`: A JSON array of JSON objects containing the enemy AI for each emotion. Enemies in OMORI work by running a percent chance on each skill, and if the chance fails, it will move down to the next chance and try again, and usually changes these chances based on their emotion. **It is important to note that the last skill in this list MUST have a chance of 100 or your enemy may not do anything on their turn.**
   - `emotion`: The emotion that this set of AI logic pertains to.
   - `entries`: A JSON array containing JSON objects holding each entry of this AI logic. The game will roll each entry in order, moving down to the next one if the prior one fails its roll.
      - `chance`: The percent chance, out of 100, for this skill to be used.
      - `skill`: The skill to use if the roll is successful.

### File Structure
A valid file structure of a custom enemy can be found below, starting from the root folder of the mod. All custom enemy folders must be placed in a parent folder called `enemies`.
```
MyMod
|  enemies
|    MyEnemy
|      my_enemy.json
|      my_enemy_atlas.png
|  mod.json
```

### Example JSON
A shortened example JSON showing the implementation of a Lost Sprout Mole can be found below:
```
{
	"name": "My Sprout Mole",
	"atlas": "my_enemy_atlas.png",
	"width": 140,
	"height": 218,
	"animation": [
		{
			"emotion": "angry",
			"fps": 5,
			"frames": [16, 17, 18, 19]
		},
		{
			"emotion": "happy",
			"fps": 5,
			"frames": [20, 21, 22, 23]
		},
		{
			"emotion": "hurt",
			"fps": 5,
			"frames": [5, 6, 7, 8]
		},
		{
			"emotion": "neutral",
			"fps": 5,
			"frames": [0, 1, 2, 3]
		},
		{
			"emotion": "sad",
			"fps": 5,
			"frames": [12, 13, 14, 15]
		},
		{
			"emotion": "toast",
			"fps": 5,
			"frames": [8, 9, 10, 11]
		}
	],
	"hp": 170,
	"juice": 75,
	"atk": 22,
	"def": 10,
	"spd": 13,
	"lck": 5,
	"hit": 95,
	"invalidStates": ["enraged", "furious", "depressed", "miserable", "ecstatic", "manic", "afraid", "stressed"],
	"equippedSkills": ["LSMAttack", "LSMDoNothing", "LSMRunAround"],
	"ai": [
		{
			"emotion": "happy",
			"entries": [
				{
					"chance": 35,
					"skill": "LSMAttack",
				},
				{
					"chance": 35,
					"skill": "LSMDoNothing",
				},
				{
					"chance": 100,
					"skill": "LSMRunAround",
				}
			]
		},
		{
			"emotion": "sad",
			"entries": [
				{
					"chance": 30,
					"skill": "LSMAttack",
				},
				{
					"chance": 55,
					"skill": "LSMDoNothing",
				},
				{
					"chance": 100,
					"skill": "LSMRunAround",
				}
			]
		},
		{
			"emotion": "angry",
			"entries": [
				{
					"chance": 60,
					"skill": "LSMAttack",
				},
				{
					"chance": 20,
					"skill": "LSMDoNothing",
				},
				{
					"chance": 100,
					"skill": "LSMRunAround",
				}
			]
		},
		{
			"emotion": "neutral",
			"entries": [
				{
					"chance": 55,
					"skill": "LSMAttack",
				},
				{
					"chance": 35,
					"skill": "LSMDoNothing",
				},
				{
					"chance": 100,
					"skill": "LSMRunAround",
				}
			]
		}
	]
}