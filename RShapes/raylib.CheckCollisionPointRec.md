Check if point is inside rectangle

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|point |  | |
|rec |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
box = {x:100, y:100, width:200, height:150}
mousePos = raylib.GetMousePosition
if raylib.CheckCollisionPointRec(mousePos, box) then print "Mouse is over the box!"
```
