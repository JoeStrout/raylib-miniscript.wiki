Get the vector between two pinch points, as a map with x and y

## Parameters

None.

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
if raylib.GetGestureDetected == raylib.GESTURE_PINCH_IN then
    v = raylib.GetGesturePinchVector
    print "Pinch vector: " + v[0] + ", " + v[1]
end if
```
