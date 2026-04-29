Draw a billboard

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|camera |  | |
|texture |  | |
|position |  | |
|scale | 1.0 | |
|tint | WHITE | |

## Return value

None.

## Notes

## Example

```miniscript
// Inside BeginMode3D / EndMode3D:
camera = {position:[0,5,10], target:[0,0,0], up:[0,1,0], fovy:45, projection:raylib.CAMERA_PERSPECTIVE}
tex = raylib.LoadTexture("sprite.png")
raylib.DrawBillboard(camera, tex, [0,1,0], 2.0, raylib.WHITE)
```
