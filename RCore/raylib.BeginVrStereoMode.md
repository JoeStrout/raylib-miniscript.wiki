Begin VR drawing configuration. Not supported on web

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|config |  | |

## Return value

None.

## Notes

## Example

```miniscript
device = raylib.LoadVrStereoConfig(raylib.GetVrDeviceInfo(raylib.HMD_OCULUS_RIFT_CV1))
raylib.BeginDrawing
raylib.ClearBackground raylib.BLACK
raylib.BeginVrStereoMode device
// draw VR scene here
raylib.EndVrStereoMode
raylib.EndDrawing
```
