Compute matrix determinant

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|mat | MatrixIdentity | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
mat = raylib.MatrixIdentity
d = raylib.MatrixDeterminant(mat)
print d  // 1 (determinant of identity matrix)
```
