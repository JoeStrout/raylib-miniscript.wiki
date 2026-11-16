Release the RawData returned by LoadWaveSamples early, leaving it empty (optional; it is freed automatically otherwise)

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|samples |  | |

## Return value

None.

## Notes

## Example

```miniscript
raylib.InitAudioDevice
wave = raylib.LoadWave("resources/beep.wav")
samples = raylib.LoadWaveSamples(wave)
// ... process samples ...
raylib.UnloadWaveSamples samples
raylib.UnloadWave wave
raylib.CloseAudioDevice
```
