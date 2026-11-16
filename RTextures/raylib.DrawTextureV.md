Draw a texture with position defined as a Vector2

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|texture |  | |
|position | [0, 0] | |
|tint | WHITE | |

## Return value

None.

## Notes

## Example

```miniscript
tex = raylib.LoadTexture("sprite.png")
raylib.BeginDrawing
  raylib.ClearBackground raylib.BLACK
  raylib.DrawTextureV tex, [100, 80], raylib.WHITE
raylib.EndDrawing
raylib.UnloadTexture tex
```
