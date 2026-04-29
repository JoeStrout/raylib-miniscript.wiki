Hides mouse cursor

## Parameters

None.

## Return value

None.

## Notes

## Example

```miniscript
raylib.InitWindow 800, 600, "Hide Cursor Demo"
raylib.HideCursor
while not raylib.WindowShouldClose
    raylib.BeginDrawing
    raylib.ClearBackground color.white
    raylib.DrawText "Cursor is hidden", 10, 10, 20, color.black
    raylib.EndDrawing
end while
raylib.CloseWindow
```
