Copy a wave to a new wave

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|wave |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |map|

## Notes

## Example

```miniscript
raylib.InitAudioDevice
wave = raylib.LoadWave("resources/beep.wav")
copy = raylib.WaveCopy(wave)
raylib.UnloadWave copy
raylib.UnloadWave wave
raylib.CloseAudioDevice
```
