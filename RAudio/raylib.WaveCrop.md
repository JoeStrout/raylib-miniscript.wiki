Crop wave in place to the frames from initFrame up to (not including) finalFrame.  Does nothing if the range is invalid

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|wave |  | |
|initFrame | 0 | |
|finalFrame | 100 | |

## Return value

None.

## Notes

## Example

```miniscript
raylib.InitAudioDevice
wave = raylib.LoadWave("resources/beep.wav")
raylib.WaveCrop wave, 0, 4000  // keep only first 4000 frames
sound = raylib.LoadSoundFromWave(wave)
raylib.PlaySound sound
raylib.UnloadSound sound
raylib.UnloadWave wave
raylib.CloseAudioDevice
```
