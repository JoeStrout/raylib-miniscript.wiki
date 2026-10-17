Decompose a transformation matrix into its rotational, translational and scaling components and remove shear TODO: WARNING: Following raymath convention and make the function self-contained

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
