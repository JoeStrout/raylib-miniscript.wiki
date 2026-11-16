Check if point lies on the line segment between points p1 and p2, within a margin of threshold pixels

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|point |  | |
|p1 |  | |
|p2 |  | |
|threshold |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
// Check if a point is within 5 pixels of the line
hit = raylib.CheckCollisionPointLine([205, 150], [100, 100], [300, 200], 5)
if hit then print "Point is near the line!"
```
