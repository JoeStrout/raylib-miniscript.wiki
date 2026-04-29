Draw text (custom sprite font) within an image (destination)

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|dst |  | |
|font |  | |
|text |  | |
|position |  | |
|fontSize |  | |
|spacing |  | |
|tint |  | |

## Return value

None.

## Notes

## Example

```miniscript
font = raylib.LoadFont("myfont.ttf")
img = raylib.GenImageColor(200, 40, raylib.BLACK)
raylib.ImageDrawTextEx img, font, "Hello!", [5, 5], 20, 2, raylib.WHITE
raylib.ExportImage img, "label_custom.png"
raylib.UnloadImage img
raylib.UnloadFont font
```
