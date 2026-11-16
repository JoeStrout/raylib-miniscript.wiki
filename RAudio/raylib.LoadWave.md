Load wave data from file.  Returns null on failure

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|fileName |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |map|

## Notes

## Example

```miniscript
raylib.InitAudioDevice
wave = raylib.LoadWave("resources/beep.wav")
if raylib.IsWaveValid(wave) then print "Wave loaded"
raylib.UnloadWave wave
raylib.CloseAudioDevice
```
