Create an image from text (custom sprite font) WARNING: Module required: rtext

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|font |  | |
|text |  | |
|fontSize |  | |
|spacing |  | |
|tint |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |map|

## Notes

## Example

```miniscript
font = raylib.LoadFont("font.ttf")
img = raylib.ImageTextEx(font, "Hello", 20, 2, raylib.WHITE)
raylib.UnloadImage img
raylib.UnloadFont font
```
