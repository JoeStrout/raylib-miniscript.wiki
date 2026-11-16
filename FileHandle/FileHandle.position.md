Get the current read/write position in the file (an error if the file is not open)

## Parameters

None.

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
import "file"
fh = file.open("data.txt", "r")
fh.read 10   // advance 10 bytes
print fh.position   // 10
fh.close
```
