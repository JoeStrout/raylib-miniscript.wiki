Get collision info between ray and quad (points in counter-clockwise winding), as a map with hit, distance, point and normal

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|ray |  | |
|p1 |  | |
|p2 |  | |
|p3 |  | |
|p4 |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |map|

## Notes

## Example

```miniscript
ray = {position:[0,5,0], direction:[0,-1,0]}
p1 = [-1,0,-1]
p2 = [-1,0,1]
p3 = [1,0,1]
p4 = [1,0,-1]
rc = raylib.GetRayCollisionQuad(ray, p1, p2, p3, p4)
if rc.hit then
    print "Hit quad at: " + rc.point
end if
```
