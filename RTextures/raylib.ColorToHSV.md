Get HSV values for a color, as a map: x=hue in degrees [0..360], y=saturation and z=value in [0..1]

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
// Convert RED to HSV — hue should be 0 degrees
hsv = raylib.ColorToHSV(raylib.RED)
print hsv  // [0, 1, 1]
```
