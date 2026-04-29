Draw text (default font) within an image (destination)

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|dst |  | |
|text |  | |
|posX | 0 | |
|posY | 0 | |
|fontSize | 20 | |
|color | BLACK | |

## Return value

None.

## Notes

## Example

```miniscript
img = raylib.GenImageColor(200, 40, raylib.BLACK)
raylib.ImageDrawText img, "Hello, World!", 5, 5, 20, raylib.WHITE
raylib.ExportImage img, "label.png"
raylib.UnloadImage img
```
