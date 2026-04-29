Replace text string REQUIRES: strstr(), strncpy() WARNING: Allocated memory must be manually freed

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
