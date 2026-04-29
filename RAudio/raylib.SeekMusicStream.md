Seek music to a certain position (in seconds)

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|music |  | |
|position | 0 | |

## Return value

None.

## Notes

## Example

```miniscript
raylib.InitAudioDevice
music = raylib.LoadMusicStream("resources/music.ogg")
raylib.PlayMusicStream music
raylib.SeekMusicStream music, 30  // jump to 30 seconds in
raylib.UnloadMusicStream music
raylib.CloseAudioDevice
```
