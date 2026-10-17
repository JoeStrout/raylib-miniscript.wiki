Draw rectangle outline with line thickness

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|rec |  | |
|thick | 1 | |
|color | WHITE | |

## Return value

None.

## Notes

## Example

```miniscript
// Draw a thick outlined rectangle using a Rectangle map
rec = {x:50, y:50, width:200, height:100}
raylib.DrawRectangleLinesEx rec, 4, raylib.RED
```
