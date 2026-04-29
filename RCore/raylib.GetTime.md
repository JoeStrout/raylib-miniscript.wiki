Get elapsed time measure in seconds since InitTimer()

## Parameters

None.

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
t = raylib.GetTime
// Animate a sine wave based on elapsed time
y = 300 + sin(t * 2) * 100
```
