Set pan for a sound

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|sound |  | |
|pan | 0.5 | |

## Return value

None.

## Notes

## Example

```miniscript
raylib.InitAudioDevice
sound = raylib.LoadSound("resources/beep.wav")
raylib.SetSoundPan sound, 0.0  // pan left
raylib.PlaySound sound
raylib.UnloadSound sound
raylib.CloseAudioDevice
```
