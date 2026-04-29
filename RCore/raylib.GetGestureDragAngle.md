Get drag angle NOTE: Angle in degrees, horizontal-right is 0, counterclockwise

## Parameters

None.

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
if raylib.GetGestureDetected == raylib.GESTURE_DRAG then
    angle = raylib.GetGestureDragAngle
    print "Drag angle: " + angle + " degrees"
end if
```
