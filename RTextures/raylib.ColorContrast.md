Get color with contrast correction, contrast goes from -1.0 to 1.0

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|color |  | |
|contrast |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |map|

## Notes

## Example

```miniscript
// Increase contrast of a color
highContrast = raylib.ColorContrast(raylib.GREEN, 0.8)
print highContrast
// Reduce contrast
lowContrast = raylib.ColorContrast(raylib.GREEN, -0.5)
print lowContrast
```
