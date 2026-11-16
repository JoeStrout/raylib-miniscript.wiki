Get spline point (map with x, y) for a given t from 0 to 1: Linear

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|startPos |  | |
|endPos |  | |
|t |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |map|

## Notes

## Example

```miniscript
// Get the midpoint on a linear segment between two points
pt = raylib.GetSplinePointLinear([0,0], [200,100], 0.5)
print "Midpoint: " + pt[0] + ", " + pt[1]
```
