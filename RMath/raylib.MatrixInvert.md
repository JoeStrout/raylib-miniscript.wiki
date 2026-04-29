Invert provided matrix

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
mat = raylib.MatrixTranslate(3, 0, 0)
inv = raylib.MatrixInvert(mat)
// Multiplying mat by inv gives the identity matrix
```
