Calculate the projection of v1 onto v2

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|v1 | [0, 0, 0] | |
|v2 | [0, 1, 0] | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |list|

## Notes

## Example

```miniscript
v = [3, 4, 0]
onto = [1, 0, 0]  // project onto the X axis
result = raylib.Vector3Project(v, onto)
print result  // [3, 0, 0]
```
