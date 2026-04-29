Get the last key pressed

## Parameters

None.

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
// Drain the key press queue each frame
key = raylib.GetKeyPressed
while key != 0
    print "Key pressed: " + key
    key = raylib.GetKeyPressed
end while
```
