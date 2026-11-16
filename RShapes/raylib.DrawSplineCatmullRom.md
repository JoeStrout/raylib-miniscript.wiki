Draw spline from a list of points: Catmull-Rom, minimum 4 points

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|points |  | |
|thick | 1.0 | |
|color | WHITE | |

## Return value

None.

## Notes

## Example

```miniscript
// Draw a Catmull-Rom spline through five points
pts = [[50, 200], [100, 50], [200, 250], [300, 50], [350, 200]]
raylib.DrawSplineCatmullRom pts, 2, raylib.YELLOW
```
