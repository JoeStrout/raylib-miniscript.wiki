Get gesture hold time in seconds

## Parameters

None.

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
if raylib.GetGestureDetected == raylib.GESTURE_HOLD then
    t = raylib.GetGestureHoldDuration
    print "Holding for " + t + " seconds"
end if
```
