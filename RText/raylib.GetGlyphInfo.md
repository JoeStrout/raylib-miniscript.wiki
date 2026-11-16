Get glyph info for a codepoint (Unicode character), as a map with value, offsetX, offsetY, advanceX and image.  If codepoint is not found in the font, it falls back to '?'

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|font |  | |
|codepoint |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |map|

## Notes

## Example

```miniscript
// Retrieve glyph metrics for the letter 'A'
font = raylib.GetFontDefault
info = raylib.GetGlyphInfo(font, 65)
print info.advanceX
```
