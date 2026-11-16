Check collision between bounding box and sphere; returns true or false

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|box |  | |
|center |  | |
|radius |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
box = {min:[-1,-1,-1], max:[1,1,1]}
center = [2, 0, 0]
radius = 0.8
hit = raylib.CheckCollisionBoxSphere(box, center, radius)
if hit then print "Box and sphere overlap!" else print "No collision."
```
