Get whether the file position is at the end of the file (an error if the file is not open)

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
while not fh.atEnd
    print fh.readLine
end while
fh.close
```
