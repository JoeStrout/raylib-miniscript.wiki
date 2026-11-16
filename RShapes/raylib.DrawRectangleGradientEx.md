Draw a gradient-filled rectangle with custom corner colors, in counter-clockwise order starting from the top-left

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|rec |  | |
|col1 |  | |
|col2 |  | |
|col3 |  | |
|col4 |  | |

## Return value

None.

## Notes

## Example

```miniscript
// Draw a rectangle with a different color at each corner
rec = {x:50, y:50, width:200, height:150}
raylib.DrawRectangleGradientEx rec, raylib.RED, raylib.BLUE, raylib.GREEN, raylib.YELLOW
```
