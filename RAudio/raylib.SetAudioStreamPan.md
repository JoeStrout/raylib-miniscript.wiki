Set pan for audio stream (-1.0 left, 0.0 center, 1.0 right)

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|stream |  | |
|pan | 0.0 | |

## Return value

None.

## Notes

## Example

```miniscript
raylib.InitAudioDevice
stream = raylib.LoadAudioStream(44100, 32, 1)
raylib.SetAudioStreamPan stream, -1.0  // pan left
raylib.PlayAudioStream stream
raylib.UnloadAudioStream stream
raylib.CloseAudioDevice
```
