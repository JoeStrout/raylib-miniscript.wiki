Get rotation quaternion for an angle and axis NOTE: Angle must be provided in radians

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
// 90-degree rotation around the Y axis
axis = [0, 1, 0]
angle = 90 * (pi / 180)
q = raylib.QuaternionFromAxisAngle(axis, angle)
```
