Get matrix data as a flat list of 16 numbers, in column-major order

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|mat | MatrixIdentity | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |list|

## Notes

## Example

```miniscript
mat = raylib.MatrixIdentity
floats = raylib.MatrixToFloatV(mat)
print floats.len  // 16
```
