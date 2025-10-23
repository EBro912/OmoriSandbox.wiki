# Playing Audio
The `AudioManager` handles playing BGM and SFX. You can access the following methods by using the `AudioManager.Instance` accessor. The methods use OMORI file names for all vanilla audio. You can reference the vanilla file names in the [audio](https://github.com/EBro912/OmoriSandbox/tree/master/audio) directory that OmoriSandbox uses.

### SFX
- `void PlaySFX(string, float, float)`
   - Plays the provided SFX `name` at the given `pitch` and `volume`, which both default to `1`.

### BGM
- `void PlayBGM(string)`
   - Plays the provided BGM `name`. If BGM is already playing, the new BGM will override it.

- `void StopBGM()`
   - Stops any currently playing BGM.

- `void FadeBGMTo(float, float)`
   - Fades the BGM to the given `volume` over the course of the given `seconds`.