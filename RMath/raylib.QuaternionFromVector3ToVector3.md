Calculate quaternion based on the rotation from one vector to another

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|from | [1, 0, 0] | |
|to | [0, 1, 0] | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |map|

## Notes

## Example

```miniscript
// Quaternion that rotates from +X to +Y
q = raylib.QuaternionFromVector3ToVector3([1,0,0], [0,1,0])
```
