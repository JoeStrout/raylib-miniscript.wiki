Unload wave data

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|wave |  | |

## Return value

None.

## Notes

## Example

```miniscript
raylib.InitAudioDevice
wave = raylib.LoadWave("resources/beep.wav")
raylib.UnloadWave wave
raylib.CloseAudioDevice
```
