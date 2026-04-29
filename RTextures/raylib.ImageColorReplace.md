Modify image color: replace color

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|image |  | |
|color |  | |
|replace |  | |

## Return value

None.

## Notes

## Example

```miniscript
img = raylib.GenImageColor(64, 64, raylib.RED)
// Replace all red pixels with blue
raylib.ImageColorReplace img, raylib.RED, raylib.BLUE
raylib.ExportImage img, "blue.png"
raylib.UnloadImage img
```
