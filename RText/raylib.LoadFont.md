Load a Font from file into GPU memory (VRAM).  Returns null on failure

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|fileName |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |map|

## Notes

## Example

```miniscript
// Load a TTF font, check it, then unload it
font = raylib.LoadFont("resources/myfont.ttf")
if raylib.IsFontValid(font) then
    print "Loaded OK, base size: " + font.baseSize
    raylib.UnloadFont font
end if
```
