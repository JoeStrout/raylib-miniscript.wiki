Delete a file or empty directory.  Returns null on success, or an error.

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|path |  | |

## Return value

None.

## Notes

## Example

```miniscript
import "file"
if file.exists("temp.txt") then file.delete "temp.txt"
```
