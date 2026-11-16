Check if window is currently hidden. Not supported on web

## Parameters

None.

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
raylib.InitWindow 800, 600, "Window Hidden Demo"
while not raylib.WindowShouldClose
    raylib.BeginDrawing
    raylib.ClearBackground color.white
    if raylib.IsWindowHidden then
        raylib.DrawText "Window is hidden", 10, 10, 20, color.gray
    else
        raylib.DrawText "Window is visible", 10, 10, 20, color.green
    end if
    raylib.EndDrawing
end while
raylib.CloseWindow
```
