Set pan for a music

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|music |  | |
|pan | 0.5 | |

## Return value

None.

## Notes

## Example

```miniscript
raylib.InitAudioDevice
music = raylib.LoadMusicStream("resources/music.ogg")
raylib.SetMusicPan music, 1.0  // pan right
raylib.PlayMusicStream music
raylib.UnloadMusicStream music
raylib.CloseAudioDevice
```
