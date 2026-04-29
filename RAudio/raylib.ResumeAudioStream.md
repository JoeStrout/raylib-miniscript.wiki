Resume audio stream playing

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|stream |  | |

## Return value

None.

## Notes

## Example

```miniscript
raylib.InitAudioDevice
stream = raylib.LoadAudioStream(44100, 32, 1)
raylib.PlayAudioStream stream
raylib.PauseAudioStream stream
raylib.ResumeAudioStream stream
raylib.UnloadAudioStream stream
raylib.CloseAudioDevice
```
