Check if a mouse button is NOT being pressed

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
raylib.InitWindow 800, 600, "Mouse Button Up Demo"
while not raylib.WindowShouldClose
    raylib.BeginDrawing
    raylib.ClearBackground color.white
    if raylib.IsMouseButtonUp(raylib.MOUSE_BUTTON_LEFT) then
        raylib.DrawText "Left button is up", 10, 10, 20, color.green
    else
        raylib.DrawText "Left button is held", 10, 10, 20, color.red
    end if
    raylib.EndDrawing
end while
raylib.CloseWindow
```
