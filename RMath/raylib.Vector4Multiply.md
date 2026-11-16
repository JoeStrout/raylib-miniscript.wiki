Multiply two vectors component-wise

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|v1 | [0, 0, 0, 0] | |
|v2 | [0, 0, 0, 0] | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |list|

## Notes

## Example

```miniscript
v1 = [2, 3, 4, 5]
v2 = [6, 7, 8, 9]
result = raylib.Vector4Multiply(v1, v2)
print result  // [12, 21, 32, 45]
```
