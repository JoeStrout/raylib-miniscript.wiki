Generate a font atlas Image from glyphs (a list of glyph maps, as from LoadFontData).  glyphRecs is a list of the same length, which is filled with each glyph's rectangle in the atlas.  packMethod: 0 = default, 1 = Skyline.  Returns null if the lists are empty or differ in length

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|glyphs |  | |
|glyphRecs |  | |
|fontSize |  | |
|padding |  | |
|packMethod |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |map|

## Notes

## Example

```miniscript
// Generate a font atlas image from glyph data
// (glyphs and recs are typically from raylib.LoadFontData)
glyphs = raylib.LoadFontData(fileData, 32, null, 0, 0)
recs = []
atlas = raylib.GenImageFontAtlas(glyphs, recs, glyphs.len, 32, 4, 0)
```
