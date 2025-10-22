# Creating a Basic Mod
Now that we have the dependencies imported, we can make our mod class inherit the base `Mod` class provided by OmoriSandbox. This is the class that OmoriSandbox will check for and load in your final product.

### Required Mod code

We can add `using`s for two namespaces `OmoriSandbox.Modding` and `Godot` to allow our class to implement the `Mod` base class, as well as utilize methods from the Godot engine itself. The `Mod` base class has a required function that we need to implement, which is `OnLoad`, which is called by OmoriSandbox once when it first loads your mod.

With a bit of code, we can output a simple message to the console via the Godot logger:

```
using Godot;
using OmoriSandbox.Modding;

namespace TestProject
{
    public class MyMod : Mod
    {
        public override void OnLoad()
        {
            GD.Print("Hello, world!");
        }
    }
}
```

The `Mod` base class provides two other functions for you to hook into as well:
- `OnProcess`: Called whenever Godot's `_Process` method is fired, which is every frame. Provides a `delta` value, which is the amount of delta time between the current frame and the previous frame.
- `OnUnload`: Called whenever the OmoriSandbox unloads your mod when the game is about to close.

And, that's it! You've successfully created an OmoriSandbox mod in C#. While we didn't actually add anything, this code will function as a valid "mod". We'll continue on with this code for now to explain the building process.

### Building Your Mod
When you're ready to build your mod into a `.dll`, you can navigate to `Build > Build Solution` on the top taskbar of Visual Studio, or simply press `F6` on your keyboard as a shortcut. This will begin the process of building your mod into a standalone `.dll` file that you can place in the root of your mod folder.

If there are any errors when Visual Studio tries to build your mod, they will be displayed in the `Error List` at the bottom of your screen. Clicking on the error will automatically navigate to where the error is and Visual Studio will try to explain what it is to you. Handy!

If the build is a success, your .dll file will output to `ProjectName\ProjectName\bin\Debug\net8.0\ProjectName.dll`. Navigate to this directory and copy the .dll into your mod folder. Your mod's folder should now look something like this:

```
MyMod
|  mod.json
|  ProjectName.dll
```

After launching OmoriSandbox, we can see that our mod has appeared in the mod list, and the message we wrote gets output into the console on load.
```
Hello, world!
Loaded Test Mod (testmod)
```
![test mod list](https://i.imgur.com/iGJ2o0u.png)

Congratulations! You've successfully created and built a simple mod in C# for OmoriSandbox! You can now refer to the rest of the wiki pages and documentation to learn how to add custom actors, enemies, skills, and the like to your mod.