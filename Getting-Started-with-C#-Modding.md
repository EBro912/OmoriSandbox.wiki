# Getting Started with C#
### Notice
This guide assumes you have a basic understanding of programming and the C# language. If you've never coded before, this guide will try and explain things as best as it can, however it is highly recommended you consult the official [Microsoft Documentation](https://learn.microsoft.com/en-us/dotnet/csharp/) and view the many tutorials there are online to get a basic understanding before beginning. This guide will also assume that you are developing on Windows.

### Actually Getting Started
In order to develop advanced code-driven mods for OmoriSandbox, there are two pre-requesites:

1. [Visual Studio 2022 (Community Edition)](https://visualstudio.microsoft.com/vs/)
- Free to download. Not required, but highly recommended as it automates a lot of the steps in this process. This guide will assume you are using Visual Studio.
2. .NET 8.0 or newer
- This should come pre-bundled Visual Studio. You can also download the SDK [here](https://dotnet.microsoft.com/en-us/download/dotnet/8.0).

### Setting up the development environment
When you first open Visual Studio, click **Create a new project**, then find the project template for a **Class Library**:

![A screenshot showing the Class Library preset](https://i.imgur.com/CUPcHbb.png)

Click "Next", and choose a name and location for the development files to go. After filling out the fields clicking "Next" again, ensure the `Framework` dropdown is set to `.NET 8 (Long Term support)`. If you do not see this option, make sure you have .NET 8 installed as described above.

Finally, you can click "Create" and your new project will be created! You can now continue onto the [Environment Setup](https://github.com/EBro912/OmoriSandbox/wiki/Getting-Started-with-C%23-Modding#setting-up-the-development-environment).