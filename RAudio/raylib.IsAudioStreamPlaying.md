Check if audio stream is playing

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|stream |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
raylib.InitAudioDevice
stream = raylib.LoadAudioStream(44100, 32, 1)
raylib.PlayAudioStream stream
print "Playing: " + raylib.IsAudioStreamPlaying(stream)
raylib.UnloadAudioStream stream
raylib.CloseAudioDevice
```
