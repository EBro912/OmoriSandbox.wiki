# SpriteFramesBuilder
The `SpriteFramesBuilder` class helps build animations into `SpriteFrames` without needing to rely on Godot.

You can begin creating a new `SpriteFrames` by first creating a `new SpriteFramesBuilder(string, int, int)`, which accepts an `atlasPath`, a `width`, and a `height`. (Important Note: The `atlasPath` must be the **full path from your root mod folder**. So for example, `MyMod/MyActor/my_actor_atlas.png`).

After creating a new instance of the builder, you can chain calls to `.AddEmotion(string, double, int[])` as many times as you need in order to add different animations to the SpriteFrames. This accepts the same parameters as the JSON: `emotion`, the emotion that this animation applies to, `fps`, the frames-per-second of the animation, and `indices`, which are the [atlas indicies](https://github.com/EBro912/OmoriSandbox/wiki/JSON-Modding#atlases) that the animation will use. Note that the `indices` is a `params` parameter, meaning you don't need to pass an actual array into this argument.

For actors, the `fps` value is usually **4.5**, and for enemies, the `fps` value is usually **5**.

Once you've finished adding animations, calling `.Build()` will return a built `SpriteFrames` instance that you can use for your custom actors and enemies. 

### Example
Below is an example of a custom actor using the `SpriteFramesBuilder` to generate an animation with a different frame rate than vanilla.
```
new SpriteFramesBuilder("ExampleDllMod/sprites/tony.png", 106, 106) // actors use 106x106
            .AddEmotion("angry", 12, 42, 43, 44, 45, 46, 47, 48, 49, 50)
            .AddEmotion("depressed", 12, 22, 23)
            .AddEmotion("ecstatic", 12, 12, 11, 10, 9, 8, 7, 6, 5, 4, 3, 2)
            .AddEmotion("enraged", 12, 33, 34, 35, 36, 37, 38, 39, 40, 41)
            .AddEmotion("happy", 12, 26, 27)
            .AddEmotion("hurt", 12, 31, 30, 29, 28, 32)
            .AddEmotion("neutral", 12, 24, 25)
            .AddEmotion("sad", 12, 22, 23)
            .AddEmotion("toast", 4.5, 51, 52, 53)
            .AddEmotion("victory", 12, 12, 11, 10, 9, 8, 7, 6, 5, 4, 3, 2)
            .Build();