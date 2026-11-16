Generate image: text drawn in the default font (same as ImageText)

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|text |  | |
|fontSize |  | |
|color |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |map|

## Notes

## Example

```miniscript
img = raylib.GenImageText("Hello", 20, raylib.WHITE)
tex = raylib.LoadTextureFromImage(img)
raylib.UnloadImage img
raylib.BeginDrawing
  raylib.ClearBackground raylib.BLACK
  raylib.DrawTexture tex, 10, 10, raylib.WHITE
raylib.EndDrawing
raylib.UnloadTexture tex
```
