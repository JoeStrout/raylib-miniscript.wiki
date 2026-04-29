Load directory filepaths with extension filtering and recursive directory scan Use 'DIR*' to include directories on directory scan Use '*.*' to include all file types and directories on directory scan WARNING: Directory is scanned twice, first time to get files count

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|basePath |  | |
|filter |  | |
|scanSubdirs | 0 | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |list|

## Notes

## Example

```miniscript
files = raylib.LoadDirectoryFilesEx("assets", "*.png", false)
for i in range(0, files.count - 1)
    print files.paths[i]
end for
raylib.UnloadDirectoryFiles files
```
