Get camera look-at matrix (view matrix)

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|eye | [0, 0, 1] | |
|target | [0, 0, 0] | |
|up | [0, 1, 0] | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |map|

## Notes

## Example

```miniscript
eye    = [0, 5, 10]
target = [0, 0,  0]
up     = [0, 1,  0]
view = raylib.MatrixLookAt(eye, target, up)
```
