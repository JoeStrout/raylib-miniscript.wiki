Draw a line with given thickness within an image

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|dst |  | |
|start |  | |
|end |  | |
|thick |  | |
|color |  | |

## Return value

None.

## Notes

## Example

```miniscript
img = raylib.GenImageColor(128, 128, raylib.BLACK)
// Draw a thick diagonal line (3px)
raylib.ImageDrawLineEx img, [0, 0], [127, 127], 3, raylib.WHITE
raylib.ExportImage img, "thick_line.png"
raylib.UnloadImage img
```
