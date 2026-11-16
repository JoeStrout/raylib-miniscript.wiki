Calculate squared distance between two vectors

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|v1 | [0, 0, 0] | |
|v2 | [0, 0, 0] | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
a = [0, 0, 0]
b = [1, 2, 2]
distSqr = raylib.Vector3DistanceSqr(a, b)
print distSqr  // 9
```
