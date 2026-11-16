Check collision between two bounding boxes (each defined by its min and max points); returns true or false

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|box1 |  | |
|box2 |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
box1 = {min:[-1,-1,-1], max:[1,1,1]}
box2 = {min:[0.5,-1,-1], max:[2.5,1,1]}
hit = raylib.CheckCollisionBoxes(box1, box2)
if hit then print "Boxes overlap!" else print "No collision."
```
