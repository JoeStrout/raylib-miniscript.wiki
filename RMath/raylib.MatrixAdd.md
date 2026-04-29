Add two matrices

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
result = raylib.MatrixAdd(a, b)
// Each diagonal element is now 2 (identity + identity)
```
