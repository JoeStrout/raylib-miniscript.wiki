Draw rectangle with rounded edges; roundness ranges from 0 to 1

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|rec |  | |
|roundness | 0.5 | |
|segments | 36 | |
|color | WHITE | |

## Return value

None.

## Notes

## Example

```miniscript
// Draw a rectangle with rounded corners
rec = {x:50, y:50, width:200, height:100}
raylib.DrawRectangleRounded rec, 0.3, 12, raylib.BLUE
```
