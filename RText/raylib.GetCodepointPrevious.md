Get previous codepoint in a byte sequence and bytes processed

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|text |  | |
|codepointSize | null | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |map|

## Notes

## Example

```miniscript
// Read the codepoint just before the end of a string
text = "Hi!"
result = raylib.GetCodepointPrevious(text, null)
print result.codepoint   // 33 (= '!')
print result.advance
```
