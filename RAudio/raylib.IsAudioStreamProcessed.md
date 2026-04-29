Check if any audio stream buffers requires refill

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
if raylib.IsAudioStreamProcessed(stream) then print "Buffer needs refill"
raylib.UnloadAudioStream stream
raylib.CloseAudioDevice
```
