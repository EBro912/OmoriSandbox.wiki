# Playing Animations
The `AnimationManager` handles playing any vanilla OMORI animations in battle, as well as other things like screen shake and certain skills' special animations. You can access the following methods by using the `AnimationManager.Instance` accessor. Note that the animations use the base game animation IDs. If you have a decompiled copy of OMORI, you can find these IDs in the `data/Animations.json` file or by opening the project in RPGMaker and using the in-game animation viewer and database. If you do not have a decompiled copy, you can view the [animations.json](https://github.com/EBro912/OmoriSandbox/blob/master/animations/animations.json) file that OmoriSandbox uses for reference.

### Basic Animations
- `void PlayAnimation(int, Actor, bool)`
   - Plays the given Animation ID centered on the provided `Actor`. If `targetsEnemy` is true, the animation will play on the enemy layer.

- `void PlayScreenAnimation(int, bool)`
   - Plays the given Animation ID centered on the screen. If `targetsEnemy` is true, the animation will play on the enemy layer.

- `Task WaitForAnimation(int, Actor, bool)`
   - Plays the given Animation ID centered on the provided `Actor`. Returns an awaitable task that finishes when the animation finishes. If `targetsEnemy` is true, the animation will play on the enemy layer.

- `Task WaitForScreenAnimation(int, Actor, bool)`
   - Plays the given Animation ID centered on the screen. Returns an awaitable task that finishes when the animation finishes. If `targetsEnemy` is true, the animation will play on the enemy layer.

### Special Animations

- `Task WaitForReleaseEnergy()`
   - Plays the Release Energy animation centered on the screen. Returns an awaitable task that finishes when the animation finishes.

- `Task WaitForReleaseEnergyBasil()`
   - Plays the Basil version of the Release Energy animation centered on the screen. Returns an awaitable task that finishes when the animation finishes.

- `Task WaitForRedHands()`
   - Plays the Red Hands animation centered on the screen. Returns an awaitable task that finishes when the animation finishes.

- `Task WaitForFlowerCrown()`
   - Plays the Flower Crown animation centered on the screen. Returns an awaitable task that finishes when the animation finishes.

- `void PlayPhotograph()`
   - Plays the Photograph animation centered on the screen.

### Screen Shake
- `void InitShake(Shake)`
   - Begins a screenshake using the values set by the given `Shake` struct. If a screenshake is already playing, the new one will override it.