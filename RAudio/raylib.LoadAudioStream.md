Load an audio stream, to play PCM data you supply with UpdateAudioStream.  sampleRate is in Hz; sampleSize is 8, 16 or 32 (float) bits

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|sampleRate | 44100 | |
|sampleSize | 32 | |
|channels | 1 | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |map|

## Notes

## Example

```miniscript
raylib.InitAudioDevice
stream = raylib.LoadAudioStream(44100, 32, 1)
if raylib.IsAudioStreamValid(stream) then print "Stream ready"
raylib.UnloadAudioStream stream
raylib.CloseAudioDevice
```
