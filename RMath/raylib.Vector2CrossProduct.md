Calculate two vectors cross product

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|v1 | [0, 0] | |
|v2 | [0, 0] | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
v1 = [1, 0]
v2 = [0, 1]
cross = raylib.Vector2CrossProduct(v1, v2)
print cross  // 1 (the Z component of the 3D cross product)
```
