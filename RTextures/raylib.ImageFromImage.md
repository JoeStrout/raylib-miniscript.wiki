Create an image from another image piece

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|image |  | |
|rec |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |map|

## Notes

## Example

```miniscript
img = raylib.LoadImage("spritesheet.png")
// Extract a 64x64 region from the sheet
frame = raylib.ImageFromImage(img, {x:0, y:0, width:64, height:64})
raylib.ExportImage frame, "frame0.png"
raylib.UnloadImage frame
raylib.UnloadImage img
```
