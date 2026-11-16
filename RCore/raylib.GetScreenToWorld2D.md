Get world space position for a 2D camera screen space position, as a map with x and y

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
