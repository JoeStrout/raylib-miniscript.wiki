Get the number of characters (codepoints) in text.  An invalid UTF-8 sequence counts as one '?' (0x3f) codepoint

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|text |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
// Count the number of codepoints in a UTF-8 string
count = raylib.GetCodepointCount("Hello!")
print count  // 6
```
