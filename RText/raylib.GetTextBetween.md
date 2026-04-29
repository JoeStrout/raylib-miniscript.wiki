Get text between two strings

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|text |  | |
|begin |  | |
|end |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
// Extract the text between two delimiter strings
result = raylib.GetTextBetween("Hello [World] Goodbye", "[", "]")
print result  // "World"
```
