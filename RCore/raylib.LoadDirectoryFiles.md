Get a list of the paths of files and directories in a directory (not recursive), with the directory path prepended. Returns an empty list on web

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|dirPath |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |list|

## Notes

## Example

```miniscript
files = raylib.LoadDirectoryFiles(".")
for i in range(0, files.count - 1)
    print files.paths[i]
end for
raylib.UnloadDirectoryFiles files
```
