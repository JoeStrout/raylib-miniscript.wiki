Generate image: radial gradient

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
// White center fading to black at the edges
img = raylib.GenImageGradientRadial(128, 128, 0.0, raylib.WHITE, raylib.BLACK)
tex = raylib.LoadTextureFromImage(img)
raylib.UnloadImage img
raylib.BeginDrawing
  raylib.ClearBackground raylib.BLACK
  raylib.DrawTexture tex, 0, 0, raylib.WHITE
raylib.EndDrawing
raylib.UnloadTexture tex
```
