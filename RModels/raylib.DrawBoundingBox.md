Draw a bounding box with wires

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|box |  | |
|color | WHITE | |

## Return value

None.

## Notes

## Example

```miniscript
// Inside BeginMode3D / EndMode3D:
box = {min:[-1,-1,-1], max:[1,1,1]}
raylib.DrawBoundingBox(box, raylib.GREEN)
```
