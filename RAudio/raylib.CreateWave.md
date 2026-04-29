CreateWave

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|frameCount |  | |
|sampleRate |  | |
|sampleSize |  | |
|channels |  | |
|samples |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |map|

## Notes

## Example

```miniscript
raylib.InitAudioDevice
wave = raylib.CreateWave(1, 44100, 16)
if raylib.IsWaveValid(wave) then print "Wave created successfully"
raylib.UnloadWave wave
raylib.CloseAudioDevice
```
