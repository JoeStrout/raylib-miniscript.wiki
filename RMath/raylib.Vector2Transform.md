Transforms a Vector2 by a given Matrix

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|v | [0, 0] | |
|mat | MatrixIdentity | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |list|

## Notes

## Example

```miniscript
v = [1, 0]
mat = raylib.MatrixIdentity
result = raylib.Vector2Transform(v, mat)
print result  // [1, 0] (identity transform, unchanged)
```
