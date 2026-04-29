Set pitch for audio stream (1.0 is base level)

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|stream |  | |
|pitch | 1.0 | |

## Return value

None.

## Notes

## Example

```miniscript
raylib.InitAudioDevice
stream = raylib.LoadAudioStream(44100, 32, 1)
raylib.SetAudioStreamPitch stream, 1.5  // higher pitch
raylib.PlayAudioStream stream
raylib.UnloadAudioStream stream
raylib.CloseAudioDevice
```
