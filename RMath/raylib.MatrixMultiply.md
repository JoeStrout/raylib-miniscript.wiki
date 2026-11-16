Multiply two matrices; note that the order of the arguments matters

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
// Combine a translation and a rotation
t = raylib.MatrixTranslate(5, 0, 0)
r = raylib.MatrixRotateY(0.5)
combined = raylib.MatrixMultiply(t, r)
```
