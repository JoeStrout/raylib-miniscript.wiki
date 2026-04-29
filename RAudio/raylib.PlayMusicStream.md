Start music playing (open stream) from beginning

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|music |  | |

## Return value

None.

## Notes

## Example

```miniscript
raylib.InitAudioDevice
music = raylib.LoadMusicStream("resources/music.ogg")
raylib.PlayMusicStream music
// each frame: raylib.UpdateMusicStream music
raylib.UnloadMusicStream music
raylib.CloseAudioDevice
```
