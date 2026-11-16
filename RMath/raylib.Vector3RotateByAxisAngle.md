Rotate vector v around axis by angle (in radians)

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|v | [0, 0, 0] | |
|axis | [0, 1, 0] | |
|angle | 0 | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |list|

## Notes

## Example

```miniscript
v = [1, 0, 0]
axis = [0, 1, 0]   // rotate around Y axis
angle = pi / 2     // 90 degrees
result = raylib.Vector3RotateByAxisAngle(v, axis, angle)
print result  // approximately [0, 0, -1]
```
