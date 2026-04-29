Get number of touch points

## Parameters

None.

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
raylib.InitWindow 800, 600, "Touch Demo"
while not raylib.WindowShouldClose
    raylib.BeginDrawing
    raylib.ClearBackground color.white
    n = raylib.GetTouchPointCount
    raylib.DrawText "Touch points: " + n, 10, 10, 20, color.black
    raylib.EndDrawing
end while
raylib.CloseWindow
```
