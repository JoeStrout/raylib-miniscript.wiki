Get the samples of wave as a RawData of 32-bit floats (frameCount * channels of them, channels interleaved), normalized to the range -1 to 1.  Returns null if wave is invalid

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
