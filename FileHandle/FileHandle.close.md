Close the file handle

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
if fh != null then
    print fh.readLine
    fh.close
end if
```
