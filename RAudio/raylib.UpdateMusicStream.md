Update (re-fill) music buffers if data already processed; call this every frame while music is playing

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
// call every frame while music is playing:
raylib.UpdateMusicStream music
raylib.UnloadMusicStream music
raylib.CloseAudioDevice
```
