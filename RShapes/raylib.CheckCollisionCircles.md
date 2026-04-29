Check collision between two circles

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|center1 |  | |
|radius1 |  | |
|center2 |  | |
|radius2 |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
hit = raylib.CheckCollisionCircles([100, 100], 30, [150, 110], 25)
if hit then print "Circles are overlapping!"
```
