Get window position on monitor, as a map with x and y. Not supported on web

## Parameters

None.

## Return value

|Condition |Return Value|
|------|------|
|(always) |list|

## Notes

## Example

```miniscript
raylib.InitWindow 800, 600, "Window Position Demo"
while not raylib.WindowShouldClose
    raylib.BeginDrawing
    raylib.ClearBackground color.white
    pos = raylib.GetWindowPosition
    raylib.DrawText "Window at: " + pos[0] + ", " + pos[1], 10, 10, 20, color.black
    raylib.EndDrawing
end while
raylib.CloseWindow
```
