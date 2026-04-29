Negate provided vector (invert direction)

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|v | [0, 0, 0] | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |list|

## Notes

## Example

```miniscript
v = [1, -2, 3]
result = raylib.Vector3Negate(v)
print result  // [-1, 2, -3]
```
