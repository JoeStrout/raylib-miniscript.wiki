Change the current working directory.  Returns null on success, or an error.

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
file.setdir "/home/user/projects"
print file.curdir   // "/home/user/projects"
```
