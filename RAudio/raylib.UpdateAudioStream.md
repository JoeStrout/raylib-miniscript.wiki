Update audio stream buffers with data, a list of sample values (ints for 8- or 16-bit streams, floats otherwise), with the channels interleaved for a stereo stream (left, right, left, ...).  Only one buffer of the stream is updated, and only once it has been processed: check IsAudioStreamProcessed first

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|stream |  | |
|data |  | |

## Return value

None.

## Notes

## Example

```miniscript
raylib.InitAudioDevice
stream = raylib.LoadAudioStream(44100, 32, 1)
raylib.PlayAudioStream stream
// each frame, when buffer needs refill:
if raylib.IsAudioStreamProcessed(stream) then
    raylib.UpdateAudioStream stream, audioData
end if
raylib.UnloadAudioStream stream
raylib.CloseAudioDevice
```
