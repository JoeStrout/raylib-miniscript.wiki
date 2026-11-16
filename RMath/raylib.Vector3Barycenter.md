Compute barycentric coordinates (u, v, w), returned as {x, y, z}, for point p with respect to triangle (a, b, c). Assumes p lies in the plane of the triangle

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|p | [0, 0, 0] | |
|a | [0, 0, 0] | |
|b | [0, 0, 0] | |
|c | [0, 0, 0] | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |list|

## Notes

## Example

```miniscript
// Point at the centroid of the triangle
a = [0, 0, 0]
b = [3, 0, 0]
c = [0, 3, 0]
p = [1, 1, 0]
bary = raylib.Vector3Barycenter(p, a, b, c)
print bary  // barycentric coordinates of p in triangle abc
```
