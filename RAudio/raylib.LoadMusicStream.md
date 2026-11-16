Load music stream from file.  Returns null on failure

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
music = raylib.LoadMusicStream("resources/music.ogg")
raylib.PlayMusicStream music
raylib.UnloadMusicStream music
raylib.CloseAudioDevice
```
