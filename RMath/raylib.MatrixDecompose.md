Decompose a transformation matrix into translation, rotation and scale (removing any shear); returns a map with keys translation (Vector3), rotation (Quaternion) and scale (Vector3)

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
mat = raylib.MatrixTranslate(5, 0, 0)
parts = raylib.MatrixDecompose(mat)
print parts.translation  // [5, 0, 0]
print parts.scale        // [1, 1, 1]
```
