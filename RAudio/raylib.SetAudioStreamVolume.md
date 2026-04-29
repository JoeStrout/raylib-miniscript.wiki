Set volume for audio stream (1.0 is max level)

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|stream |  | |
|volume | 1.0 | |

## Return value

None.

## Notes

## Example

```miniscript
raylib.InitAudioDevice
stream = raylib.LoadAudioStream(44100, 32, 1)
raylib.SetAudioStreamVolume stream, 0.5
raylib.PlayAudioStream stream
raylib.UnloadAudioStream stream
raylib.CloseAudioDevice
```
