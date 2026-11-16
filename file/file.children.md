Get a list of file and directory names in the given directory (default: the current directory), or an error if it cannot be read

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|path |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |list|

## Notes

## Example

```miniscript
import "file"
names = file.children(".")
for n in names
    print n
end for
```
