Get max value for each pair of components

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
v1 = [1, 5, 2, 8]
v2 = [3, 2, 7, 4]
result = raylib.Vector4Max(v1, v2)
print result  // [3, 5, 7, 8]
```
