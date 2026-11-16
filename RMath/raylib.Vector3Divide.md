Divide v1 by v2 component-wise

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|v1 | [0, 0, 0] | |
|v2 | [1, 1, 1] | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |list|

## Notes

## Example

```miniscript
v1 = [6, 9, 12]
v2 = [2, 3, 4]
result = raylib.Vector3Divide(v1, v2)
print result  // [3, 3, 3]
```
