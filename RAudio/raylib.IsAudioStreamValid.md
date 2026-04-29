Checks if an audio stream is valid (buffers initialized)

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
if raylib.IsAudioStreamValid(stream) then print "Stream is valid"
raylib.UnloadAudioStream stream
raylib.CloseAudioDevice
```
