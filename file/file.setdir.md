Change the current working directory; returns true on success, false on failure

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|path |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
import "file"
file.setdir "/home/user/projects"
print file.curdir   // "/home/user/projects"
```
