Get perspective projection matrix

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|left | -1 | |
|right | 1 | |
|bottom | -1 | |
|top | 1 | |
|nearPlane | 0.01 | |
|farPlane | 1000 | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |map|

## Notes

## Example

```miniscript
proj = raylib.MatrixFrustum(-1, 1, -1, 1, 0.1, 100)
```
