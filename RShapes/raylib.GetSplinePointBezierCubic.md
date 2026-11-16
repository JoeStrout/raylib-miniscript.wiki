Get spline point (map with x, y) for a given t from 0 to 1: Cubic Bezier

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|p1 |  | |
|c2 |  | |
|c3 |  | |
|p4 |  | |
|t |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |map|

## Notes

## Example

```miniscript
// Get the midpoint on a cubic Bezier segment
pt = raylib.GetSplinePointBezierCubic([50,200], [100,50], [250,350], [350,200], 0.5)
print "Point: " + pt[0] + ", " + pt[1]
```
