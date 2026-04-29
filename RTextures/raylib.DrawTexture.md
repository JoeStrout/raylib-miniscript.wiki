Draw a texture

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|texture |  | |
|posX | 0 | |
|posY | 0 | |
|tint | WHITE | |

## Return value

None.

## Notes

## Example

```miniscript
tex = raylib.LoadTexture("sprite.png")
raylib.BeginDrawing
  raylib.ClearBackground raylib.BLACK
  raylib.DrawTexture tex, 100, 80, raylib.WHITE
raylib.EndDrawing
raylib.UnloadTexture tex
```
