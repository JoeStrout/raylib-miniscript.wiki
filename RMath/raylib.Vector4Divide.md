Divide v1 by v2 component-wise

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|v1 | [0, 0, 0, 0] | |
|v2 | [1, 1, 1, 1] | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |list|

## Notes

## Example

```miniscript
v1 = [8, 6, 4, 2]
v2 = [2, 3, 2, 1]
result = raylib.Vector4Divide(v1, v2)
print result  // [4, 2, 2, 2]
```
