Stop reproducing a sound

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|sound |  | |

## Return value

None.

## Notes

## Example

```miniscript
raylib.InitAudioDevice
sound = raylib.LoadSound("resources/beep.wav")
raylib.PlaySound sound
raylib.StopSound sound
raylib.UnloadSound sound
raylib.CloseAudioDevice
```
