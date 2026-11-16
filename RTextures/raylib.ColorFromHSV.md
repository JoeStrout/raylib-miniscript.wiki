Get a color from HSV values. Hue is in degrees [0..360]; saturation and value are [0.0..1.0]. NOTE: Color->HSV->Color conversion may not yield exactly the same color due to rounding errors

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|hue |  | |
|saturation |  | |
|value |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |map|

## Notes

## Example

```miniscript
// Get a red color from HSV values (hue=0, full saturation and value)
c = raylib.ColorFromHSV(0, 1, 1)
print c  // same as raylib.RED
```
