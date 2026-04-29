Get master volume (listener)

## Parameters

None.

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
raylib.InitAudioDevice
vol = raylib.GetMasterVolume
print "Master volume: " + vol
raylib.CloseAudioDevice
```
