Draw a circle in 3D world space, rotated rotationAngle degrees around rotationAxis

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|center |  | |
|radius | 1.0 | |
|rotationAxis | [0, 1, 0] | |
|rotationAngle | 0 | |
|color | WHITE | |

## Return value

None.

## Notes

## Example

```miniscript
// Inside BeginMode3D / EndMode3D:
raylib.DrawCircle3D [0,0,0], 1.5, [0,1,0], 0, raylib.RED
```
