Replace text string REQUIRES: strstr(), memcpy() NOTE: Limited text replace functionality, using static string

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
