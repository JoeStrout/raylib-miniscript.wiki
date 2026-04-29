Checks if a music stream is valid (context and buffers initialized)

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
if raylib.IsMusicValid(music) then print "Music loaded successfully"
raylib.UnloadMusicStream music
raylib.CloseAudioDevice
```
