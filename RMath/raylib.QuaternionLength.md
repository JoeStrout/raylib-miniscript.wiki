Computes the length of a quaternion

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|q | QuaternionIdentity | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
q = raylib.QuaternionIdentity
print raylib.QuaternionLength(q)  // 1 (identity is already unit length)
```
