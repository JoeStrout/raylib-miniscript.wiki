Check if a sound is playing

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
raylib.PlaySound sound
print "Sound playing: " + raylib.IsSoundPlaying(sound)
raylib.UnloadSound sound
raylib.CloseAudioDevice
```
