Build a Font from its parts, e.g. for an SDF font.  glyphs is a list of maps (value, offsetX, offsetY, advanceX, image), recs a matching list of each glyph's rectangle in texture.  The font takes over texture, so UnloadFont unloads it; glyph images are copied.  Returns null if the lists are empty or differ in length, or the font is not valid

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|baseSize |  | |
|glyphs |  | |
|recs |  | |
|texture |  | |
|glyphPadding | 0 | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |map|

## Notes

## Example

```miniscript
// Construct a Font map from pre-built glyph data and atlas texture
// (glyphs, recs, and tex are typically obtained from LoadFontData + GenImageFontAtlas)
font = raylib.MakeFont(32, glyphs, recs, tex, 4)
if raylib.IsFontValid(font) then
    raylib.DrawTextEx font, "Custom font", [10, 10], 32, 1, raylib.WHITE
end if
```
