Get color normalized as a map of values [0..1]: x=red, y=green, z=blue, w=alpha

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|color |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |map|

## Notes

## Example

```miniscript
// Get normalized [r, g, b, a] values for RED
v = raylib.ColorNormalize(raylib.RED)
print v  // [1, 0, 0, 1]
```
