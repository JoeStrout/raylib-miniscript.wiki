Calculate two vectors cross product

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|v1 | [0, 0, 0] | |
|v2 | [0, 0, 0] | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |list|

## Notes

## Example

```miniscript
v1 = [1, 0, 0]
v2 = [0, 1, 0]
cross = raylib.Vector3CrossProduct(v1, v2)
print cross  // [0, 0, 1] (Z-axis)
```
