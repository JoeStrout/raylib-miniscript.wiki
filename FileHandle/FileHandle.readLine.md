Read the next line from the file, or null at the end of the file

## Parameters

None.

## Return value

|Condition |Return Value|
|------|------|
|(always) |string|

## Notes

## Example

```miniscript
import "file"
fh = file.open("data.txt", "r")
line = fh.readLine
print line
fh.close
```
