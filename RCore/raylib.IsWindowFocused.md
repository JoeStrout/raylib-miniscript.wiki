Check if window has the focus

## Parameters

None.

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
raylib.InitWindow 800, 600, "Window Focused Demo"
while not raylib.WindowShouldClose
    raylib.BeginDrawing
    raylib.ClearBackground color.white
    if raylib.IsWindowFocused then
        raylib.DrawText "Window has focus", 10, 10, 20, color.green
    else
        raylib.DrawText "Window lost focus", 10, 10, 20, color.gray
    end if
    raylib.EndDrawing
end while
raylib.CloseWindow
```
