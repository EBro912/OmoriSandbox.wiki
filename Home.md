Welcome to the OmoriSandbox wiki! Here you can mainly find tutorials on how to create your own mods for the sandbox, ranging from simple file/JSON driven modding to advanced C# driven modding. Keep an eye on the wiki as pages may be added, updated, or removed as the sandbox is developed.

## About OmoriSandbox Modding
The current modding capabilites of OmoriSandbox can currently be split into two possible methods of creating mods. Note that the two of these can be combined into one single "mod", so your mod can (and usually will) use both types of modding. After choosing the type of mod you'd like to create, head on over to the **Getting Started** page to begin creating your mod.

Documentation is also available for both types of modding, split up by section. If you opt for C# modding, while most methods are documented in this wiki, Intellisense documentation is readily available for all methods available to you in your mod.

### JSON/Direct File Modding
- Simple modding through JSON files or direct files. No coding required.
- Allows the addition of custom BGM, SFX, and Battlebacks, as well as basic Actors and Enemies.
- Cannot create custom skills, items, or unique actor/enemy behavior. Any JSON created actors and enemies must use existing skills and enemies use basic OMORI style battle AI.
- Easy to setup and create.

### C# .DLL Modding
- Advanced modding through C# code compiled into a .dll.
- Allows direct access to the game, which enables full customization of Actors, Enemies, Skills, Items, and other behavior.
- Allows direct access to the Godot engine the game runs on, allowing for even more customization if desired.
- Requires a lot more setup and requires basic knowledge of C# coding.


### Examples
Examples of both JSON and C# mods are available in the [examples](https://github.com/EBro912/OmoriSandbox/tree/master/examples) folder of the repository.