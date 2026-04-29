Get touch position Y for touch point 0 (relative to screen size)

## Parameters

None.

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
raylib.InitWindow 800, 600, "Touch Y Demo"
while not raylib.WindowShouldClose
    raylib.BeginDrawing
    raylib.ClearBackground color.white
    y = raylib.GetTouchY
    raylib.DrawText "Touch Y: " + y, 10, 10, 20, color.black
    raylib.EndDrawing
end while
raylib.CloseWindow
```
