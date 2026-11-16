Get the glyph index of a Unicode codepoint in font.  If codepoint is not found in the font, it falls back to '?'

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|font |  | |
|codepoint |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
// Get the glyph index for the letter 'A' in the default font
font = raylib.GetFontDefault
idx = raylib.GetGlyphIndex(font, 65)
print idx
```
