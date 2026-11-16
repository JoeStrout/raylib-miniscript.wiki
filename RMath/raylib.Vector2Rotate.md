Rotate vector by angle (in radians)

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|v | [0, 0] | |
|angle | 0 | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |list|

## Notes

## Example

```miniscript
v = [1, 0]
angle = pi / 2   // 90 degrees in radians
result = raylib.Vector2Rotate(v, angle)
print result  // approximately [0, 1]
```
