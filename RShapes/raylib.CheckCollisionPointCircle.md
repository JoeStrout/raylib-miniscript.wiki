Check if point is inside circle

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|point |  | |
|center |  | |
|radius |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
mousePos = raylib.GetMousePosition
hit = raylib.CheckCollisionPointCircle(mousePos, [200, 200], 50)
if hit then print "Mouse is inside the circle!"
```
