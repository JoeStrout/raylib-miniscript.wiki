Generate image: square gradient

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|width | 256 | |
|height | 256 | |
|density | 0.5 | |
|inner | WHITE | |
|outer | BLACK | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |map|

## Notes

## Example

```miniscript
// White center with black corners, square gradient
img = raylib.GenImageGradientSquare(128, 128, 0.0, raylib.WHITE, raylib.BLACK)
tex = raylib.LoadTextureFromImage(img)
raylib.UnloadImage img
raylib.BeginDrawing
  raylib.ClearBackground raylib.BLACK
  raylib.DrawTexture tex, 0, 0, raylib.WHITE
raylib.EndDrawing
raylib.UnloadTexture tex
```
