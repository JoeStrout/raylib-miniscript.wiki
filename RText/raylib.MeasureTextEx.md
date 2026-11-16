Measure text size for Font; returns a map with x (width) and y (height)

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|font |  | |
|text |  | |
|fontSize | 20 | |
|spacing | 0 | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
// Measure text dimensions using a custom font
font = raylib.LoadFont("resources/myfont.ttf")
if raylib.IsFontValid(font) then
    size = raylib.MeasureTextEx(font, "Hello!", 24, 1)
    print "Width: " + size[0] + "  Height: " + size[1]
    raylib.UnloadFont font
end if
```
