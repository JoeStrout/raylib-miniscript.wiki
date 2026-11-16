Load VR stereo config for VR simulator device parameters (a VrDeviceInfo map). Not supported on web

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|device |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |map|

## Notes

## Example

```miniscript
device = raylib.GetVrDeviceInfo(raylib.HMD_DEFAULT_DEVICE)
config = raylib.LoadVrStereoConfig(device)
// ... render in VR stereo mode ...
raylib.UnloadVrStereoConfig config
```
