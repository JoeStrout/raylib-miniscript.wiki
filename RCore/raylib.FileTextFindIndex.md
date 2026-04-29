Find text index position in existing file WARNING: DEPENDENCY: [rtext] module

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|fileName |  | |
|search |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
idx = raylib.FileTextFindIndex("hello world", "world")
print "Found at index: " + idx   // prints 6
```
