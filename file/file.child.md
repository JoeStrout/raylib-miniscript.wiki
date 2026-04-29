Combine a parent path and child name into a single path

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|parentPath |  | |
|childName |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
import "file"
p = file.child("/home/user", "docs")
print p   // "/home/user/docs"
```
