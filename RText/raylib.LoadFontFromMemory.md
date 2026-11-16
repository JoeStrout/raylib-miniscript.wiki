Load a font from a RawData buffer.  fileType is the file extension, e.g. ".ttf".  codepoints is a list of ints or a string (null for the default set, 32..126); codepointCount is ignored.  Returns null on failure

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|fileType |  | |
|fileData |  | |
|fontSize |  | |
|codepoints | null | |
|codepointCount | 0 | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |map|

## Notes

## Example

```miniscript
// Load a font from raw file data already in memory
fileData = file.loadRaw("resources/myfont.ttf")
font = raylib.LoadFontFromMemory(".ttf", fileData, 32, null, 0)
if raylib.IsFontValid(font) then
    raylib.DrawTextEx font, "From memory!", [10, 10], 32, 1, raylib.WHITE
    raylib.UnloadFont font
end if
```
