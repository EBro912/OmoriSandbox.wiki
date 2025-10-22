# Getting Started
The first step of creating any mod for OmoriSandbox is creating the `mod.json` file. This file is like the unique identifier that the game can use to load your mod, including the description and author information. The file MUST be called `mod.json` and MUST be placed in the root folder of your mod in order for the Sandbox to find and begin loading your mod.

### File Contents

- `id` (Required): The unique identifer of your mod. Can be any value, but must be a *globally unique* value.
- `name` (Required): The name of your mod.
- `description` (Required): A short description of what your mod does. Excessively long values will be cut off in the in-game mod list.
- `author` (Required): The author or authors of the mod.
- `version` (Required): The [Semantic Version](https://semver.org/) of your mod, in the format of `X.Y.Z`. (e.g. `1.0.0`)
- `icon` (Optional): The path to an icon used for your mod in the mod list. This file can be named anything, but must be in `.png` format. If you leave this empty, a default icon will be given to your mod.

### Example File
An example working `mod.json` file can be found below:
```
{
	"id": "examplemod",
	"name": "ExampleMod",
	"description": "An example mod for OmoriSandbox",
	"author": "alltoasters",
	"version": "1.0.0",
	"icon": "my_icon.png"
}
```

### Next Steps
After creating your `mod.json`, you are ready to begin modding. Your current modding directory should look something like this (assuming you have already placed your mod folder into the `mods` folder). You can access the `mods` folder by navigating to `%appdata%\Roaming\Godot\app_userdata\OmoriSandbox`, or by clicking the `Open Mods Folder` in-game.

```
OmoriSandbox
|  mods
|    MyMod
|      mod.json
```

You can view the various wiki sections on the sidebar in order to learn how to add different things to the sandbox.