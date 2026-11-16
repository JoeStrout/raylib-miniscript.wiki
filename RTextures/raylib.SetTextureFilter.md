Set texture scaling filter mode (a TEXTURE_FILTER_* value)

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|texture |  | |
|filter |  | |

## Return value

None.

## Notes

## Example

```miniscript
tex = raylib.LoadTexture("sprite.png")
raylib.SetTextureFilter tex, raylib.TEXTURE_FILTER_LINEAR
raylib.DrawTexture tex, 0, 0, raylib.WHITE
raylib.UnloadTexture tex
```
