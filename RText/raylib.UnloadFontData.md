Unload font glyphs info data (RAM)

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|glyphs |  | |

## Return value

None.

## Notes

## Example

```miniscript
glyphs = raylib.LoadFontData(fileData, 32, null, 0)
// ... use glyphs ...
raylib.UnloadFontData glyphs
```
