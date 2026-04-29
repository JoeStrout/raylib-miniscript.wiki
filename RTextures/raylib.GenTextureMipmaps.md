Generate GPU mipmaps for a texture

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|texture |  | |

## Return value

None.

## Notes

## Example

```miniscript
tex = raylib.LoadTexture("sprite.png")
raylib.GenTextureMipmaps tex
// tex now has GPU mipmaps generated
raylib.UnloadTexture tex
```
