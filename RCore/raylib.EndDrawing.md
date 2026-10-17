End canvas (framebuffer) drawing and swap buffers (double buffering)

## Parameters

None.

## Return value

None.

## Notes

## Example

```miniscript
raylib.InitWindow 800, 600, "EndDrawing"
while not raylib.WindowShouldClose
    raylib.BeginDrawing
    raylib.ClearBackground raylib.BLACK
    // ... draw stuff ...
    raylib.EndDrawing
end while
raylib.CloseWindow
```
