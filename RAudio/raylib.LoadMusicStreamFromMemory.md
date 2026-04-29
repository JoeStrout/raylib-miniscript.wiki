Load music stream from memory buffer, fileType refers to extension: i.e. ".wav" WARNING: File extension must be provided in lower-case

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|fileType |  | |
|data |  | |
|dataSize |  | |

## Return value

None.

## Notes

## Example

```miniscript
raylib.InitAudioDevice
data = file.loadRaw("resources/music.ogg")
music = raylib.LoadMusicStreamFromMemory(".ogg", data)
if raylib.IsMusicValid(music) then raylib.PlayMusicStream music
raylib.UnloadMusicStream music
raylib.CloseAudioDevice
```
