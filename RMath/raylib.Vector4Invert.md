Get the component-wise reciprocal of the vector (1/x, 1/y, 1/z, 1/w)

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|v | [1, 1, 1, 1] | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |list|

## Notes

## Example

```miniscript
v = [2, 4, 8, 16]
result = raylib.Vector4Invert(v)
print result  // [0.5, 0.25, 0.125, 0.0625]
```
