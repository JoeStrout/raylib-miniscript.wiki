Replace text in an existing file; returns 0 on success. Not supported on web

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|fileName |  | |
|search |  | |
|replacement |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
result = raylib.FileTextReplace("hello world", "world", "there")
print result   // prints "hello there"
```
