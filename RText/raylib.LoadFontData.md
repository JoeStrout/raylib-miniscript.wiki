Load glyph data from TTF font data (a RawData), for use with GenImageFontAtlas or MakeFont.  codepoints is a list of ints or a string (null for 32..126); codepointCount is ignored.  type: 0 = default, 1 = bitmap, 2 = SDF.  Returns a list of glyph maps (value, offsetX, offsetY, advanceX, image); release the images with UnloadFontData

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|fileData |  | |
|fontSize |  | |
|codepoints | null | |
|codepointCount | 0 | |
|type | 0 | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |list|

## Notes

## Example

```miniscript
// Load glyph data from raw TTF file bytes for the ASCII printable range
fileData = file.loadRaw("resources/myfont.ttf")
glyphs = raylib.LoadFontData(fileData, 32, null, 0, 0)
print "Loaded " + glyphs.len + " glyphs"
raylib.UnloadFontData glyphs
```
