Add two vectors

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
v1 = [1, 2, 3, 4]
v2 = [5, 6, 7, 8]
result = raylib.Vector4Add(v1, v2)
print result  // [6, 8, 10, 12]
```
