Set the default buffer size (in frames) for new audio streams

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|size | 4096 | |

## Return value

None.

## Notes

## Example

```miniscript
raylib.InitAudioDevice
raylib.SetAudioStreamBufferSizeDefault 4096
stream = raylib.LoadAudioStream(44100, 32, 1)
raylib.UnloadAudioStream stream
raylib.CloseAudioDevice
```
