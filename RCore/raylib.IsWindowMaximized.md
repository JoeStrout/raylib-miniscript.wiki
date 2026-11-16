Check if window has been maximized. Not supported on web

## Parameters

None.

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
raylib.InitWindow 800, 600, "Window Maximized Demo"
while not raylib.WindowShouldClose
    raylib.BeginDrawing
    raylib.ClearBackground color.white
    if raylib.IsWindowMaximized then
        raylib.DrawText "Window is maximized", 10, 10, 20, color.blue
    else
        raylib.DrawText "Window is not maximized", 10, 10, 20, color.black
    end if
    raylib.EndDrawing
end while
raylib.CloseWindow
```
