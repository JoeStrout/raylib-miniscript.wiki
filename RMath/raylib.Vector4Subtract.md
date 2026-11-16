Subtract two vectors (v1 - v2)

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
v1 = [5, 7, 9, 11]
v2 = [1, 2, 3, 4]
result = raylib.Vector4Subtract(v1, v2)
print result  // [4, 5, 6, 7]
```
