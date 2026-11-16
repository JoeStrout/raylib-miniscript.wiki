Get the current working directory ("" once sandboxed, and on web)

## Parameters

None.

## Return value

|Condition |Return Value|
|------|------|
|(always) |string|

## Notes

## Example

```miniscript
raylib.InitWindow 800, 600, "Working Directory Demo"
dir = raylib.GetWorkingDirectory
raylib.BeginDrawing
raylib.ClearBackground color.white
raylib.DrawText "Working dir: " + dir, 10, 10, 20, color.black
raylib.EndDrawing
raylib.CloseWindow
```
