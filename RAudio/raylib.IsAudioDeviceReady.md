Check if the audio device has been initialized successfully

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
if raylib.IsAudioDeviceReady then
    print "Audio device is ready"
end if
raylib.CloseAudioDevice
```
