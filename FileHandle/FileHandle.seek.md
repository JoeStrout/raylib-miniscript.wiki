Move the read/write position within the file (an error if the file is not open)

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|pos | 0 | |

## Return value

None.

## Notes

The position is clamped to the file: a negative value seeks to the start, and
anything past the end seeks to the end.

## Example

```miniscript
import "file"
fh = file.open("data.txt", "r")
print fh.readLine
fh.seek 0        // back to the beginning
print fh.readLine  // the same line again
fh.close
```
