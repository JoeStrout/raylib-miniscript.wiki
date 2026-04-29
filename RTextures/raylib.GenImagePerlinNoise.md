Generate image: perlin noise

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|width |  | |
|height |  | |
|offsetX |  | |
|offsetY |  | |
|scale |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |map|

## Notes

## Example

```miniscript
img = raylib.GenImagePerlinNoise(128, 128, 0, 0, 4.0)
tex = raylib.LoadTextureFromImage(img)
raylib.UnloadImage img
raylib.BeginDrawing
  raylib.ClearBackground raylib.BLACK
  raylib.DrawTexture tex, 0, 0, raylib.WHITE
raylib.EndDrawing
raylib.UnloadTexture tex
```
