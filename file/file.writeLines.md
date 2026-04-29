Write a list of strings (or a single string) to a text file

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|path |  | |
|lines |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
import "file"
lines = ["line one", "line two", "line three"]
file.writeLines "output.txt", lines
```
