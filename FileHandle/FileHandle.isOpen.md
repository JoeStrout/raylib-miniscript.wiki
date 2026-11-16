Get whether the file handle is still open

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
if not (fh isa error) and fh.isOpen then
    print "file is open"
    fh.close
end if
```
