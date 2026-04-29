Get touch position X for touch point 0 (relative to screen size)

## Parameters

None.

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
raylib.InitWindow 800, 600, "Touch X Demo"
while not raylib.WindowShouldClose
    raylib.BeginDrawing
    raylib.ClearBackground color.white
    x = raylib.GetTouchX
    raylib.DrawText "Touch X: " + x, 10, 10, 20, color.black
    raylib.EndDrawing
end while
raylib.CloseWindow
```
