Load wave from memory buffer, fileType refers to extension: i.e. ".wav" WARNING: File extension must be provided in lower-case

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
