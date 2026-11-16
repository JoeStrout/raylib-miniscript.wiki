Get 2D camera transform matrix (camera map as for BeginMode2D)

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|camera |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |map|

## Notes

## Example

```miniscript
cam = {offset:[400,300], target:[0,0], rotation:0, zoom:1}
mat = raylib.GetCameraMatrix2D(cam)
print "2D camera matrix obtained."
```
