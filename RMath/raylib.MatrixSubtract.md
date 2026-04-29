Subtract two matrices (left - right)

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|left | MatrixIdentity | |
|right | MatrixIdentity | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |map|

## Notes

## Example

```miniscript
a = raylib.MatrixIdentity
b = raylib.MatrixIdentity
result = raylib.MatrixSubtract(a, b)
// Result is the zero matrix (identity minus itself)
```
