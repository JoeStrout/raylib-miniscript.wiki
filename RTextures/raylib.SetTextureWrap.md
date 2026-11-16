Set texture wrapping mode (a TEXTURE_WRAP_* value)

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|texture |  | |
|wrap |  | |

## Return value

None.

## Notes

## Example

```miniscript
tex = raylib.LoadTexture("tile.png")
raylib.SetTextureWrap tex, raylib.TEXTURE_WRAP_REPEAT
raylib.DrawTexture tex, 0, 0, raylib.WHITE
raylib.UnloadTexture tex
```
