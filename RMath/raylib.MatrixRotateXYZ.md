Get xyz-rotation matrix NOTE: Angle must be provided in radians

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|angle | [0, 0, 0] | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |map|

## Notes

## Example

```miniscript
// Rotate 10° around X, 45° around Y, 30° around Z (in radians)
angles = [10*(pi/180), 45*(pi/180), 30*(pi/180)]
r = raylib.MatrixRotateXYZ(angles)
```
