Also delete the heap-allocated Sound

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|alias |  | |

## Return value

None.

## Notes

## Example

```miniscript
raylib.InitAudioDevice
sound = raylib.LoadSound("resources/beep.wav")
alias = raylib.LoadSoundAlias(sound)
raylib.PlaySound alias
raylib.UnloadSoundAlias alias
raylib.UnloadSound sound
raylib.CloseAudioDevice
```
