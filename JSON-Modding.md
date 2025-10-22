# JSON Modding
JSON modding is mainly used to add basic actors and enemies to the sandbox, without requiring any actual coding. Each actor or enemy you add must be placed in their own sub-folder, containing a `.json` file handling all the logic and a `.png` file containing the spritesheet for that actor/enemy.

### Atlases
Before beginning adding custom characters, it's important to understand the **Atlas** system used by the game. Internally, OmoriSandbox refers to spritesheets as an [Atlas](https://en.wikipedia.org/wiki/Texture_atlas). For actors, the modloader will split your atlas into `106x106` chunks in order for the animation to fit inside of the stat box, and handle each chunk as a potential "frame" of animation, starting at index 0 from the top left of the image. For enemies, the size value can be changed in the JSON, as long as each "frame" of the enemy animation is the provided size. 

Animation atlases in vanilla OMORI usually treat one "row" of the atlas as a single emotion. It is recommended that you also lay your spritesheet out that way for organization, however the modloader techncially does not care where each frame of your animation is on the atlas, as long as each one is the same predefined size. However, atlas indicies will always increment starting from 0 at the top left, moving towards the right of the atlas and down when it hits an edge.

As shown in the below example, using Omori's vanilla atlas, the "atlas index" increases as described above:

![An example image showing atlas indexing](https://i.imgur.com/5SgQg51.png)

Going off of the indicies above, Omori's "neutral" animation would be `[0, 1, 2]`, while his "happy" animation would be `[3, 4, 5]`. Both actors and enemies use this same indexing system when working with custom character JSON.