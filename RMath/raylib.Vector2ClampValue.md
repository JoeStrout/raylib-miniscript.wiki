Clamp the magnitude of the vector between two min and max values

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|v | [0, 0] | |
|min | 0 | |
|max | 1 | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |list|

## Notes

## Example

```miniscript
v = [3, 4]   // length 5
result = raylib.Vector2ClampValue(v, 0, 3)
print result  // scaled so magnitude is 3: [1.8, 2.4]
```
