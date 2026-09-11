Multiply matrix components by value

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|left | MatrixIdentity | |
|value | 1 | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |map|

## Notes

## Example

```miniscript
mat = raylib.MatrixIdentity
scaled = raylib.MatrixMultiplyValue(mat, 2.0)
// Every element of the identity matrix is multiplied by 2
```
