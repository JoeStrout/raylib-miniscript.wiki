Check if any music is playing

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
print "Music playing: " + raylib.IsMusicStreamPlaying(music)
raylib.UnloadMusicStream music
raylib.CloseAudioDevice
```
