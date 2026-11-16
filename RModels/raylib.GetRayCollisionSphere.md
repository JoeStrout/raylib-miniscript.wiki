Get collision info between ray and sphere, as a map with hit, distance, point and normal

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|ray |  | |
|center |  | |
|radius |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |map|

## Notes

## Example

```miniscript
ray = {position:[0,5,0], direction:[0,-1,0]}
rc = raylib.GetRayCollisionSphere(ray, [0,0,0], 1.5)
if rc.hit then
    print "Hit sphere at distance: " + rc.distance
end if
```
