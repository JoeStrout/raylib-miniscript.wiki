Set volume for music (1.0 is max level)

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|music |  | |
|volume | 1.0 | |

## Return value

None.

## Notes

## Example

```miniscript
raylib.InitAudioDevice
music = raylib.LoadMusicStream("resources/music.ogg")
raylib.SetMusicVolume music, 0.5
raylib.PlayMusicStream music
raylib.UnloadMusicStream music
raylib.CloseAudioDevice
```
