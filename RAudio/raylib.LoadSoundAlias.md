Load a sound alias: a clone of source that shares its sample data, so it can play at the same time.  The alias keeps source alive; unload it with UnloadSoundAlias

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|source |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
raylib.InitAudioDevice
sound = raylib.LoadSound("resources/beep.wav")
alias = raylib.LoadSoundAlias(sound)
raylib.PlaySound alias
raylib.UnloadSoundAlias alias
raylib.UnloadSound sound
raylib.CloseAudioDevice
```
