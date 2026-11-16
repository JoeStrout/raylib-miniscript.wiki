Check if provided path points to a file. Not supported on web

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
path = raylib.GetWorkingDirectory
if raylib.IsPathFile(path) then
    print path + " is a file"
else
    print path + " is a directory"
end if
```
