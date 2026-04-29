Read all lines from a text file, returning a list of strings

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
lines = file.readLines("data.txt")
for line in lines
    print line
end for
```
