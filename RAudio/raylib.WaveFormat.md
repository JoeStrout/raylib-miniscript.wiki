Convert wave in place to the given sampleRate (Hz), sampleSize (8, 16 or 32 bits) and number of channels

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|wave |  | |
|sampleRate | 44100 | |
|sampleSize | 16 | |
|channels | 2 | |

## Return value

None.

## Notes

## Example

```miniscript
raylib.InitAudioDevice
wave = raylib.LoadWave("resources/beep.wav")
raylib.WaveFormat wave, 44100, 16, 2  // convert to 44100 Hz, 16-bit, stereo
sound = raylib.LoadSoundFromWave(wave)
raylib.PlaySound sound
raylib.UnloadSound sound
raylib.UnloadWave wave
raylib.CloseAudioDevice
```
