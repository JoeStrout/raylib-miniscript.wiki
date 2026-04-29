Get spline point for a given t [0.0f .. 1.0f], Quadratic Bezier

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|p1 |  | |
|c2 |  | |
|p3 |  | |
|t |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |map|

## Notes

## Example

```miniscript
// Get the midpoint on a quadratic Bezier segment
pt = raylib.GetSplinePointBezierQuad([50,200], [200,50], [350,200], 0.5)
print "Point: " + pt[0] + ", " + pt[1]
```
