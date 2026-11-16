Create a directory at the given path.  Returns null on success, or an error.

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
if not file.exists("output") then file.makedir "output"
```
