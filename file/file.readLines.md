Read all lines from a text file, returning a list of strings (or an error if the file cannot be read)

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
if lines isa error then exit lines.message
for line in lines
    print line
end for
```
