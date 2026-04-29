Get transform matrix for camera

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|camera |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |map|

## Notes

## Example

```miniscript
cam = {position:[0,5,10], target:[0,0,0], up:[0,1,0], fovy:45, projection:raylib.CAMERA_PERSPECTIVE}
mat = raylib.GetCameraMatrix(cam)
print "Camera matrix obtained."
```
