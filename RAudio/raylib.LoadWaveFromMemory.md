Load wave from a RawData buffer.  fileType is the file extension in lower case, e.g. ".wav".  dataSize limits how many bytes are used (0 or more than the buffer's length uses all of it).  Returns null on failure

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|fileType |  | |
|fileData |  | |
|dataSize |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |map|

## Notes

## Example

```miniscript
raylib.InitAudioDevice
data = file.loadRaw("resources/beep.wav")
wave = raylib.LoadWaveFromMemory(".wav", data)
if raylib.IsWaveValid(wave) then print "Wave loaded from memory"
raylib.UnloadWave wave
raylib.CloseAudioDevice
```
