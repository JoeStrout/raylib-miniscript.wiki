Draw rectangle outline WARNING: All Draw*Lines() functions use RL_LINES for drawing, it implies flushing the current batch and changing draw mode to RL_LINES but it solves another issue: https://github.com/raysan5/raylib/issues/3884

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|x | 0 | |
|y | 0 | |
|width | 256 | |
|height | 256 | |
|color |  | |

## Return value

None.

## Notes

## Example

```miniscript
// Draw the outline of a rectangle
raylib.DrawRectangleLines 50, 50, 200, 100, raylib.WHITE
```
