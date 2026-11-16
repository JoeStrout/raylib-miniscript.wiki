Replace all occurrences of search in text with replacement, with no length limit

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
result = raylib.TextReplaceAlloc("Hello World", "World", "MiniScript")
print result   // "Hello MiniScript"
```
