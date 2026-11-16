Draw a billboard texture defined by source rectangle, with scaling and rotation (in degrees)

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|camera |  | |
|texture |  | |
|rec |  | |
|position |  | |
|up | [0, 1, 0] | |
|size | [1, 1] | |
|origin | [0.5, 0.5] | |
|rotation | 0 | |
|tint | WHITE | |

## Return value

None.

## Notes

## Example

```miniscript
// Inside BeginMode3D / EndMode3D:
camera = {position:[0,5,10], target:[0,0,0], up:[0,1,0], fovy:45, projection:raylib.CAMERA_PERSPECTIVE}
tex = raylib.LoadTexture("sprite.png")
source = {x:0, y:0, width:64, height:64}
raylib.DrawBillboardPro camera, tex, source, [0,1,0], [0,1,0], [2,2], [0.5,0.5], 0, raylib.WHITE
```
