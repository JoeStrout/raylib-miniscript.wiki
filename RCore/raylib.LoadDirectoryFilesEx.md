Get a list of file paths in a directory, filtered by extension (e.g. ".png;.jpg"), optionally scanning subdirectories. Use "*.*" to include all files and directories, "FILES*" for only files, or "DIRS*" for only directories. Returns an empty list once sandboxed, and on web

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
