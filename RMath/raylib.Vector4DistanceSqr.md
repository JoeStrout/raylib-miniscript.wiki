Calculate squared distance between two vectors

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|v1 | [0, 0, 0, 0] | |
|v2 | [0, 0, 0, 0] | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
v1 = [0, 0, 0, 0]
v2 = [1, 2, 2, 0]
distSqr = raylib.Vector4DistanceSqr(v1, v2)
print distSqr  // 9
```
