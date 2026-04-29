Get a quaternion for a given rotation matrix

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|mat | MatrixIdentity | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |map|

## Notes

## Example

```miniscript
mat = raylib.MatrixRotateY(45 * (pi / 180))
q = raylib.QuaternionFromMatrix(mat)
```
