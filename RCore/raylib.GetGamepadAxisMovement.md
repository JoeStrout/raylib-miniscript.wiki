Get movement value (-1 to 1) for a gamepad axis

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|gamepad | 0 | |
|axis |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
// Read left stick horizontal axis on gamepad 0
lx = raylib.GetGamepadAxisMovement(0, raylib.GAMEPAD_AXIS_LEFT_X)
print "Left stick X: " + lx
```
