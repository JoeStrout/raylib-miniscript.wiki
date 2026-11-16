Get the component-wise reciprocal of the vector (1/x, 1/y, 1/z)

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|v | [0, 0, 0] | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |list|

## Notes

## Example

```miniscript
v = [2, 4, 8]
result = raylib.Vector3Invert(v)
print result  // [0.5, 0.25, 0.125]
```
