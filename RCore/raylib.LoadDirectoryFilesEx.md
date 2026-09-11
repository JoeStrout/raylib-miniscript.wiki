Load directory filepaths with extension filtering and recursive directory scan Use "*.*" to include all files and directories on scan Use "FILES*" to include only files on scan Use "DIRS*" to include only directories on scan WARNING: Directory is scanned twice, first time to get paths count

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
