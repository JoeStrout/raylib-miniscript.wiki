Get latest detected gesture (a GESTURE_* constant)

## Parameters

None.

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
g = raylib.GetGestureDetected
if g == raylib.GESTURE_TAP then
    print "Tap detected!"
end if
```
