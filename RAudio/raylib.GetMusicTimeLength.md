Get music time length (in seconds)

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|music |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
raylib.InitAudioDevice
music = raylib.LoadMusicStream("resources/music.ogg")
print "Duration: " + raylib.GetMusicTimeLength(music) + " seconds"
raylib.UnloadMusicStream music
raylib.CloseAudioDevice
```
