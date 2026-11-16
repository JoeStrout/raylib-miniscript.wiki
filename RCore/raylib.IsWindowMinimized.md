Check if window has been minimized. Not supported on web

## Parameters

None.

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
raylib.InitWindow 800, 600, "Window Minimized Demo"
while not raylib.WindowShouldClose
    raylib.BeginDrawing
    raylib.ClearBackground color.white
    if raylib.IsWindowMinimized then
        raylib.DrawText "Window is minimized", 10, 10, 20, color.gray
    else
        raylib.DrawText "Window is active", 10, 10, 20, color.green
    end if
    raylib.EndDrawing
end while
raylib.CloseWindow
```
