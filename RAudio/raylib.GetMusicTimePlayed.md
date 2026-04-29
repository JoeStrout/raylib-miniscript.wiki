Get current music time played (in seconds)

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
raylib.PlayMusicStream music
raylib.UpdateMusicStream music
print "Time played: " + raylib.GetMusicTimePlayed(music) + " seconds"
raylib.UnloadMusicStream music
raylib.CloseAudioDevice
```
