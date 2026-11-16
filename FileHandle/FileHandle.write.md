Write a string to the file; returns the number of bytes written (0 on error), or an error if the file is not open

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|data |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
import "file"
fh = file.open("log.txt", "w")
fh.write "entry 1"
fh.write "entry 2"
fh.close
```
