Calculate the dot product of two vectors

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
v1 = [1, 0, 0, 0]
v2 = [0, 1, 0, 0]
dot = raylib.Vector4DotProduct(v1, v2)
print dot  // 0 (perpendicular)
```
