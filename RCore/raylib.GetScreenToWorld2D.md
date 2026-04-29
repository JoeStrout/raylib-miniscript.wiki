Get the world space position for a 2d camera screen space position

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|position |  | |
|camera |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |map|

## Notes

## Example

```miniscript
cam = {offset:[400,300], target:[0,0], rotation:0, zoom:2}
// Convert center of screen to world coordinates
worldPos = raylib.GetScreenToWorld2D([400, 300], cam)
print "World pos: " + worldPos[0] + ", " + worldPos[1]
```
