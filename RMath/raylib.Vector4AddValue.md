Add a number to each component of vector v

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|v | [0, 0, 0, 0] | |
|add | 0 | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |list|

## Notes

## Example

```miniscript
v = [1, 2, 3, 4]
result = raylib.Vector4AddValue(v, 10)
print result  // [11, 12, 13, 14]
```
