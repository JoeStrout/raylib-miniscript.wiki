Pause music playing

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
raylib.PauseMusicStream music
raylib.UnloadMusicStream music
raylib.CloseAudioDevice
```
