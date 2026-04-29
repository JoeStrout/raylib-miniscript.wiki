Checks if wave data is valid (data loaded and parameters)

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|wave |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
raylib.InitAudioDevice
wave = raylib.LoadWave("resources/beep.wav")
if raylib.IsWaveValid(wave) then print "Wave loaded successfully"
raylib.UnloadWave wave
raylib.CloseAudioDevice
```
