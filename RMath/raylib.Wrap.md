Wrap value into the range [min, max)

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|value | 0 | |
|min | 0 | |
|max | 1 | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
// Keep an angle in the range [0, 360)
angle = 370
wrapped = raylib.Wrap(angle, 0, 360)
print wrapped  // 10

// Wrap a negative value
wrapped2 = raylib.Wrap(-10, 0, 360)
print wrapped2  // 350
```
