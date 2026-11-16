Subtract a number from each component of vector v

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|v | [0, 0, 0, 0] | |
|sub | 0 | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |list|

## Notes

## Example

```miniscript
v = [5, 7, 9, 11]
result = raylib.Vector4SubtractValue(v, 4)
print result  // [1, 3, 5, 7]
```
