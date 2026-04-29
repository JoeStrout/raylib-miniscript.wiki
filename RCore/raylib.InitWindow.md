Initialize window and OpenGL context

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|width | 960 | |
|height | 640 | |
|title | "raylib-miniscript" | |

## Return value

None.

## Notes

## Example

```miniscript
raylib.InitWindow 800, 600, "My Game"
raylib.SetTargetFPS 60
while not raylib.WindowShouldClose
    raylib.BeginDrawing
    raylib.ClearBackground color.black
    raylib.DrawText "Hello, World!", 300, 280, 24, color.white
    raylib.EndDrawing
end while
raylib.CloseWindow
```
