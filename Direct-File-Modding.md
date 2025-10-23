# Direct File Modding
File modding is the simplest form of modding in OmoriSandbox, and requires no coding or writing of JSON files, besides the `mod.json`. Note that replacing/overriding vanilla files is not supported, and this method of modding only allows *adding* new content. You are limited to adding the following via this method:

### Battlebacks
Custom battlebacks must be in `.png` format. It is highly recommended your battlebacks be as close to `640x480` pixels as possible, or parts of your battleback may be cut off or stretched in order to fill the entire battleback. Custom battlebacks must be placed in a folder called `battlebacks` in your mod's root directory.

### BGM
Custom BGM must be in `.ogg` format. As of writing, custom BGM will automatically be looped by the sandbox, however the BGM will always loop from the beginning. Therefore, if you would like your BGM to loop cleanly, the start of the song must also be your desired loop point. Custom BGM must be placed in a folder called `bgm` in your mod's root directory.

### SFX
Custom SFX must be in `.ogg` format. Adding custom SFX is mainly used for advanced modding as custom skills or behavior is the only way you can hear it, but is supported nonetheless. Custom SFX must be placed in a folder called `sfx` in your mod's root directory.

### Example Directory
An example mod structure that adds a custom battleback, BGM, and SFX can be found below:
```
MyMod
|  battlebacks
|    my_battleback.png
|  bgm
|    my_bgm.ogg
|  sfx
|    my_sfx.ogg
|  mod.json
```
