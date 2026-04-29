Checks if a sound is valid (data loaded and buffers initialized)

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|sound |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
raylib.InitAudioDevice
sound = raylib.LoadSound("resources/beep.wav")
if raylib.IsSoundValid(sound) then print "Sound loaded successfully"
raylib.UnloadSound sound
raylib.CloseAudioDevice
```
