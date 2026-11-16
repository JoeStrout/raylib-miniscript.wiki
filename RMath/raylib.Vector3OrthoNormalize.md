Orthonormalize v1 and v2 (Gram-Schmidt); returns a map with keys v1 and v2, which are normalized and orthogonal to each other

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|v1 | [1, 0, 0] | |
|v2 | [0, 1, 0] | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |map|

## Notes

## Example

```miniscript
v1 = [1, 1, 0]
v2 = [0, 1, 0]
result = raylib.Vector3OrthoNormalize(v1, v2)
// result is a map with the orthonormalized v1 and v2
print result
```
