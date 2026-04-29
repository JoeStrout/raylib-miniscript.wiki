Get x-rotation matrix NOTE: Angle must be provided in radians

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|angle | 0 | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |map|

## Notes

## Example

```miniscript
// Rotate 30 degrees around the X axis
angle = 30 * (pi / 180)
r = raylib.MatrixRotateX(angle)
```
