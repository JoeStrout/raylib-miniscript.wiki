Set master volume (listener)

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|volume | 1.0 | |

## Return value

None.

## Notes

## Example

```miniscript
raylib.InitAudioDevice
raylib.SetMasterVolume 0.75
print "Master volume: " + raylib.GetMasterVolume
raylib.CloseAudioDevice
```
