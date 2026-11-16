Replace all occurrences of search in text with replacement.  Result is limited to 1023 bytes; use TextReplaceAlloc for longer text

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|text |  | |
|search |  | |
|replacement |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
result = raylib.TextReplace("Hello World", "World", "MiniScript")
print result   // "Hello MiniScript"
```
