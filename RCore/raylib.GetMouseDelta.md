Get mouse delta between frames

## Parameters

None.

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
delta = raylib.GetMouseDelta
cameraYaw = cameraYaw + delta[0] * sensitivity
cameraPitch = cameraPitch + delta[1] * sensitivity
```
