Set pitch for music (1.0 is base level)

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|music |  | |
|pitch | 1.0 | |

## Return value

None.

## Notes

## Example

```miniscript
raylib.InitAudioDevice
music = raylib.LoadMusicStream("resources/music.ogg")
raylib.SetMusicPitch music, 0.5  // half speed / octave down
raylib.PlayMusicStream music
raylib.UnloadMusicStream music
raylib.CloseAudioDevice
```
