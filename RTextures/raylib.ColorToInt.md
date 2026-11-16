Get a color as a 32-bit integer (0xRRGGBBAA); may be negative when red >= 128

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|color |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
// Get the packed integer representation of RED
n = raylib.ColorToInt(raylib.RED)
print n  // 4278190335 (0xFF0000FF)
```
