# Setting up the development environment (contd.)
After the project finishes creating, you should be shown an near empty project with a single class called `Class1` or something similar. While the UI may be daunting, there's not much we really need to do here.

It is recommended to change the name of the generated class to something more informative by right-clicking on `Class1.cs` in the right-hand file viewer and clicking `Rename`. This tutorial will be using the name `MyMod`. After renaming the file, the following window may appear informing you that Visual Studio will change the name of the class for us as well. How thoughtful!

![](https://i.imgur.com/PxoIGf3.png)

After clicking "Yes", your empty class should now look like this:

```
namespace TestProject
{
    public class MyMod
    {

    }
}
```

### Importing Dependencies
The next step is to import the "dependencies" that the mod will use. Heading back over to the right-hand file viewer, right-click on `Dependencies` and click `Add Project Reference...`.

![Add project reference](https://i.imgur.com/z4VY1lN.png)

A new window should appear. Click `Browse...` and navigate to your OmoriSandbox folder. Open the `data_OmoriSandbox_windows_x86_64` folder, select the following files, and click `Add` and `Ok`.
- `OmoriSandbox.dll`
- `GodotSharp.dll`

After adding these two .dll files as references, your `Dependencies/Assemblies` directory should now look like this:

![dependency directory](https://i.imgur.com/ll0YJ08.png)

You're now ready to write some code! You can move on to [Creating a Basic Mod](https://github.com/EBro912/OmoriSandbox/wiki/Creating-a-Basic-Mod).