Load sound from file NOTE: The entire file is loaded to memory to be played (no-streaming)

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
sound = raylib.LoadSound("resources/beep.wav")
raylib.PlaySound sound
raylib.UnloadSound sound
raylib.CloseAudioDevice
```
