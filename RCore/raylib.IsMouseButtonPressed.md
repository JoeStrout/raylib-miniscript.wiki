Check if a mouse button has been pressed once

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|button |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
raylib.InitWindow 800, 600, "Mouse Button Pressed Demo"
count = 0
while not raylib.WindowShouldClose
    if raylib.IsMouseButtonPressed(raylib.MOUSE_BUTTON_LEFT) then count = count + 1
    raylib.BeginDrawing
    raylib.ClearBackground color.white
    raylib.DrawText "Left clicks: " + count, 10, 10, 20, color.black
    raylib.EndDrawing
end while
raylib.CloseWindow
```
