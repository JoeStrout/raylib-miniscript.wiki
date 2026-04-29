Append text at specific position and move cursor WARNING: It's up to the user to make sure appended text does not overflow the buffer!

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|text |  | |
|append |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |string|

## Notes

## Example

```miniscript
// Append " World" to "Hello"
result = raylib.TextAppend("Hello", " World")
print result  // "Hello World"
```
