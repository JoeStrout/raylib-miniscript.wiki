Load samples data from wave as a floats array NOTE 1: Returned sample values are normalized to range [-1..1] NOTE 2: Sample data allocated should be freed with UnloadWaveSamples()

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
samples = raylib.LoadWaveSamples(wave)
print "Sample count: " + samples.len
raylib.UnloadWaveSamples samples
raylib.UnloadWave wave
raylib.CloseAudioDevice
```
