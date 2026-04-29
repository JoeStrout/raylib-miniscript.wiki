Get the last char pressed

## Parameters

None.

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
// Drain the character queue each frame
ch = raylib.GetCharPressed
while ch != 0
    print "Character pressed: " + char(ch)
    ch = raylib.GetCharPressed
end while
```
