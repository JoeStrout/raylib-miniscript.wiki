Get the last gamepad button pressed. Note: returns the last button that went down; releases are not considered

## Parameters

None.

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
btn = raylib.GetGamepadButtonPressed
if btn != raylib.GAMEPAD_BUTTON_UNKNOWN then
    print "Button pressed: " + btn
end if
```
