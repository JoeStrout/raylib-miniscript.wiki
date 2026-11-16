Draw a triangle fan defined by a list of points (minimum 3). The first point is the center, shared by all triangles; the following points should be in counter-clockwise order

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|points |  | |
|color | WHITE | |

## Return value

None.

## Notes

## Example

```miniscript
// Draw a triangle fan — first point is the shared center
pts = [[200, 150], [150, 50], [250, 50], [300, 150], [250, 250], [150, 250]]
raylib.DrawTriangleFan pts, raylib.SKYBLUE
```
