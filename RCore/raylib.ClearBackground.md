Clear background (framebuffer) to color (default BLACK)

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|color | BLACK | |

## Return value

None.

## Notes

## Example

```miniscript
raylib.InitWindow 800, 600, "ClearBackground"
while not raylib.WindowShouldClose
    raylib.BeginDrawing
    raylib.ClearBackground raylib.DARKBLUE
    raylib.EndDrawing
end while
raylib.CloseWindow
```
