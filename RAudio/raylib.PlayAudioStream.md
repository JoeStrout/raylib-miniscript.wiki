Play audio stream

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|stream |  | |

## Return value

None.

## Notes

## Example

```miniscript
raylib.InitAudioDevice
stream = raylib.LoadAudioStream(44100, 32, 1)
raylib.PlayAudioStream stream
print "Streaming: " + raylib.IsAudioStreamPlaying(stream)
raylib.UnloadAudioStream stream
raylib.CloseAudioDevice
```
