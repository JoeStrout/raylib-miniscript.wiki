Begin scissor mode (define screen area for following drawing) NOTE: Scissor rec refers to bottom-left corner, changing it to upper-left

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|x |  | |
|y |  | |
|width |  | |
|height |  | |

## Return value

None.

## Notes

## Example

```miniscript
raylib.BeginDrawing
raylib.ClearBackground(raylib.RAYWHITE)
raylib.BeginScissorMode(100, 100, 400, 300)
// only pixels inside [100,100,400,300] are drawn
raylib.DrawRectangle(0, 0, 800, 600, raylib.RED)
raylib.EndScissorMode
raylib.EndDrawing
```
