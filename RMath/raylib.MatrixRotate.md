Create rotation matrix from axis and angle NOTE: Angle should be provided in radians

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|axis | [0, 1, 0] | |
|angle | 0 | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |map|

## Notes

## Example

```miniscript
// Rotate 45 degrees around the Z axis
axis = [0, 0, 1]
angle = 45 * (pi / 180)
r = raylib.MatrixRotate(axis, angle)
```
