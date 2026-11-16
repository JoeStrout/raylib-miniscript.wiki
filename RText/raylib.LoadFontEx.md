Load a font from file at fontSize (in pixels of height), with the given codepoints (a list of ints or a string of characters); null codepoints loads the default character set (32..126).  codepointCount is ignored.  Returns null on failure

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|fileName |  | |
|fontSize | 20 | |
|codepoints | null | |
|codepointCount | 0 | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |map|

## Notes

## Example

```miniscript
// Load a TTF font at 48px with the default character set
font = raylib.LoadFontEx("resources/myfont.ttf", 48, null, 0)
if raylib.IsFontValid(font) then
    raylib.DrawTextEx font, "Big text!", [50, 100], 48, 2, raylib.WHITE
    raylib.UnloadFont font
end if
```
