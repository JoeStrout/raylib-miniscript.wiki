Get the character for a Unicode codepoint, as a string

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|codepoint |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
// Convert a codepoint (e.g. 'A' = 65) back to a UTF-8 string
s = raylib.CodepointToUTF8(65)
print s  // "A"

s2 = raylib.CodepointToUTF8(9829)  // ♥
print s2
```
