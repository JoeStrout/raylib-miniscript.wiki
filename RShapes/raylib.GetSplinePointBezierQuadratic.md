Get spline point (map with x, y) for a given t from 0 to 1: Quadratic Bezier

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

Renamed from `GetSplinePointBezierQuad` in raylib 6.2.

## Example

```miniscript
// Get the midpoint on a quadratic Bezier segment
pt = raylib.GetSplinePointBezierQuadratic([50,200], [200,50], [350,200], 0.5)
print "Point: " + pt.x + ", " + pt.y
```
