Multiply two vectors component-wise

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|v1 | [0, 0, 0] | |
|v2 | [0, 0, 0] | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |list|

## Notes

## Example

```miniscript
v1 = [2, 3, 4]
v2 = [5, 6, 7]
result = raylib.Vector3Multiply(v1, v2)
print result  // [10, 18, 28]
```
