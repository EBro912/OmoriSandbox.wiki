# Creating Custom Actors in JSON
Custom Actor JSON is split up into the following fields. All fields are **required** and leaving any of the following fields blank will cause your custom actor to not be loaded.

- `name`: The name of your actor. This is how it will be shown in the in-game editor.
- `atlas`: The file path to the actor's atlas (spritesheet). It is recommended you read about [OmoriSandbox Atlases](https://github.com/EBro912/OmoriSandbox/wiki/JSON-Modding#atlases) if you have not already.
- `animation`: A JSON array containing each emotion's animation. All actors MUST at least have animations for `neutral`, `hurt`, `toast`, and `victory`, all other emotion animations are optional. Each animation entry contains the following fields:
   - `emotion`: The emotion that this animation applies to.
   - `fps`: The frames-per-second of the animations. Most vanilla actor animations use an FPS of `4.5`.
   - `frames`: A JSON array containing the atlas indicies of the animation.

The following five fields are all JSON arrays, with each index of the array pertaining to that level's stat. A actor's "max level" will be derived from the size of these arrays.
- `hp`: The actor's Max HP stat at each level.
- `juice`: The actor's Max Juice stat at each level.
- `atk`: The actor's ATK stat at each level.
- `def`: The actor's DEF stat at each level.
- `spd`: The actor's SPD stat at each level.

- `lck`: A *single value* denoting the actor's luck stat, as in OMORI luck stats do not increase per level.
- `invalidStates`: A JSON array of each state (emotion) that the actor **cannot feel**.
- `realWorld`: A `true`/`false` value denoting if this actor is considered a "real world" actor.

### File Structure
A valid file structure of a custom actor can be found below, starting from the root folder of the mod. All custom actor folders must be placed in a parent folder called `actors`.
```
MyMod
|  actors
|    MyActor
|      my_actor.json
|      my_actor_atlas.png
|  mod.json
```

### Example JSON
A shortened example JSON of a valid actor can be found below, with a max level of 5.

```
{
	"name": "MyActor",
	"atlas": "my_actor_atlas.png",
	"animation": [
		{
			"emotion": "hurt",
			"fps": 12,
			"frames": [31, 30, 29, 28, 32]
		},
		{
			"emotion": "neutral",
			"fps": 12,
			"frames": [24, 25]
		},
		{
			"emotion": "toast",
			"fps": 4.5,
			"frames": [51, 52, 53]
		},
		{
			"emotion": "victory",
			"fps": 12,
			"frames": [12, 11, 10, 9, 8, 7, 6, 5, 4, 3, 2]
		},
                // other animations below...
	],
	"hp": [37, 38, 40, 42, 47],
	"juice": [25, 31, 33, 37, 41],
	"atk": [4, 5, 6, 8, 9],
	"def": [4, 5, 5, 6, 7],
	"spd": [5, 6, 9, 12, 15],
	"lck": 7,
	"invalidStates": ["miserable", "manic", "furious", "afraid", "stressed"],
	"realWorld": false
}